# Database Design, Indexes and Aggregations

## 1. Schemas
All schemas use Mongoose timestamps and strict mode.

- **users**: name, normalized unique email, hidden password hash, role, and normalized `interests` array. Each interest is a membership in an admin-created group.
- **notes**: owner reference, title, content.
- **interests**: unique normalized name, timestamps. Admin creates groups; Users and Admins join/leave them through their profile interests.
- **posts**: author reference, group `interest`, title, body. New posts require exactly one group. Legacy posts without `interest` remain archived/unassigned and are not returned by group feeds or author-post queries.

## 2. Indexes
All custom indexes use visible Mongoose `schema.index()` declarations. MongoDB's default `_id` index serves ID lookups.

| # | Collection | Index | Query supported |
|---|---|---|---|
| 1 | users | `{ email: 1 }` unique | Login and email uniqueness |
| 2 | users | `{ createdAt: -1, _id: -1 }` | Admin user list with deterministic pagination |
| 3 | users | `{ interests: 1 }` multikey | Interest grouping, filtered membership lookup |
| 4 | notes | `{ owner: 1, createdAt: -1, _id: -1 }` | Own notes, admin owner filter, delete cascade |
| 5 | notes | `{ createdAt: -1, _id: -1 }` | Admin all-notes list |
| 6 | posts | `{ author: 1, createdAt: -1, _id: -1 }` | Required `$lookup` for a user's posts and delete cascade |
| 7 | posts | `{ interest: 1, createdAt: -1, _id: -1 }` | Group feed filter and deterministic pagination |
| 8 | interests | `{ name: 1 }` unique | Group lookup and sorted paginated catalog |

These are eight custom indexes. No speculative indexes are added for role, name, title, body or timestamps beyond the listed compound keys. Indexes increase write/storage cost; each above maps to a required query.

## 3. Aggregation 1 — users grouped by interests
The operation uses exactly one `User.aggregate()` call. No separate query/count is used for the grouping result.

```js
User.aggregate([
  { $match: interest ? { interests: interest } : {} },
  { $project: { name: 1, interests: 1 } },
  { $unwind: '$interests' },
  ...(interest ? [{ $match: { interests: interest } }] : []),
  { $group: { _id: '$interests', count: { $sum: 1 }, users: { $push: { _id: '$_id', name: '$name' } } } },
  { $project: { count: 1, users: { $slice: ['$users', 50] } } },
  { $sort: { count: -1, _id: 1 } },
  { $facet: {
      data: [{ $skip: skip }, { $limit: limit }],
      total: [{ $count: 'n' }]
  } }
], { hint: { interests: 1 } });
```

The hint forces an index scan even when no interest filter is provided; an unfiltered grouping must still scan the full interests index. Group cards expose names and IDs, not user email addresses.

## 4. Aggregation 2 — membership-filtered posts by user
The user-post operation uses one `User.aggregate()` call with `$lookup`. It requires an authenticated viewer. Non-admin viewers only receive posts from groups they belong to; Admin's read bypass omits the membership filter. Both data and total are computed in the same aggregation. Legacy posts with no group are always excluded.

```js
User.aggregate([
  { $match: { _id: new ObjectId(userId) } },
  { $project: { name: 1 } },
  { $lookup: {
      from: 'posts', localField: '_id', foreignField: 'author', as: 'posts',
      pipeline: [
        { $match: { interest: { $in: viewerInterests } } },
        { $sort: { createdAt: -1, _id: -1 } }, { $skip: skip }, { $limit: limit },
        { $project: { title: 1, body: 1, interest: 1, createdAt: 1 } }
      ]
  } },
  { $lookup: {
      from: 'posts', localField: '_id', foreignField: 'author', as: 'stats',
      pipeline: [
        { $match: { interest: { $in: viewerInterests } } },
        { $count: 'n' }
      ]
  } }
], { hint: { _id: 1 } });
```

For Admin, omit the two membership-match stages but retain a string-interest filter so archived posts stay hidden. The foreign author index supports the `$lookup`.

## 5. Group feed and pagination
`GET /interests/:interest/posts` checks the group exists and verifies membership before querying. Non-members receive 403; Admin may read any group. New posts require the author to be a member, including Admin. The feed uses `Post.find({ interest })`, sorts by `{ createdAt: -1, _id: -1 }`, and paginates/counts with index 7.

The combined `GET /posts/feed` endpoint derives memberships from the authenticated database user and queries `Post.find({ interest: { $in: memberships } })`. It uses index 7, sorts newest-first, populates only the author's name, and paginates data and count. The client cannot choose or widen the membership filter. An Admin's combined feed is limited to their own memberships; the Admin read bypass applies only to individual group feeds and the user-post aggregation.

All list routes use validated offset pagination (`page=1`, `limit=20`, max 50) and deterministic sorting. Counts use the matching index. Catalog endpoints are paginated with the unique interest-name index.

## 6. Existing data and deletion
At startup, `syncExistingMemberships()` idempotently adds each existing user interest to the Interest catalog. Existing posts without a group are not assigned automatically; they remain stored but excluded from group feeds. Deleting a user cascades to their notes and posts; the last admin cannot be deleted or demoted.

## 7. Seed data
The development seed creates ten interest groups and assigns each demo post to one of its author's memberships.
