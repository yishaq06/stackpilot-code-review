# Example output

What `/code-review` returned on a small Laravel change that added "edit comment".
(Illustrative example written for this README, not a real customer project.)

```
[BLOCKER] app/Http/Controllers/CommentController.php:41
Problem: Any logged-in user can edit any comment; there is no ownership check.
Fix: $this->authorize('update', $comment); and add CommentPolicy@update returning $user->id === $comment->user_id.

[BLOCKER] app/Http/Controllers/CommentController.php:44
Problem: $comment->update($request->all()) lets a user change user_id and post_id.
Fix: $comment->update($request->validated()); with an UpdateCommentRequest that only allows 'body'.

[MAJOR] resources/views/posts/show.blade.php:18
Problem: $comment->user->name inside @foreach runs one query per comment (N+1).
Fix: load comments with ->with('user') in PostController@show.

[MAJOR] tests/Feature/CommentTest.php
Problem: No test that a user cannot edit someone else's comment.
Fix: add a test asserting 403 for a non-owner.

Verdict: Needs rework.
Top 3 fixes: add the policy check, use validated() data, eager-load users.
```
