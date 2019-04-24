# Database Schema

## `users`

<table>
  <tr>
    <thead>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </thead>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>username</code></td>
    <td>string</td>
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td><code>email</code></td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td><code>password_digest</code></td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td><code>session_token</code></td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td><code>created_at</code></td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* index on `username, unique: true`
* index on `session_token, unique: true`

## `songs`

<table>
  <tr>
    <thead>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </thead>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>title</code></td>
    <td>string</td>
    <td>not null, indexed, default 'Untitled'</td>
  </tr>
  <tr>
    <td><code>uploader_id</code></td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td><code>created_at</code></td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* index on `title, unique: true`
* `uploader_id` references `users`
* index on `uploader_id`

## `comments`

<table>
  <tr>
    <thead>
      <th>column name</th>
      <th>data type</th>
      <th>details</th>
    </thead>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>integer</td>
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td><code>song_id</code></td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td><code>user_id</code></td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td><code>created_at</code></td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td><code>updated_at</code></td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

* `song_id` references `songs`
* `user_id` references `users`
* index on `song_id`
* index on `user_id`

