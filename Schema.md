**users**
<table>
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>username</td>
<td>string</td>
<td>not null, indexed, unique</td>
</tr>
<tr>
<td>email</td>
<td>string</td>
<td>not null, indexed, unique</td>
</tr>
<tr>
<td>password_digest</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>session_token</td>
<td>string</td>
<td>not_null, indexed, unique</td>
</tr>
<tr>
<td>created_at</td>
<td>datetime</td>
<td>not_null</td>
</tr>
<tr>
<td>updated_at</td>
<td>datetime</td>
<td>not_null</td>
</tr>
</tbody>
</table>

**messages**
<table>
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>user_id</td>
<td>integer</td>
<td>not_null, indexed, foreign key</td>
</tr>
<tr>
<td>channel_id</td>
<td>integer</td>
<td>not_null, indexed, foreign key</td>
<tr>
<td>created_at</td>
<td>datetime</td>
<td>not_null</td>
</tr>
<tr>
<td>updated_at</td>
<td>datetime</td>
<td>not_null</td>
</tr>
</tbody>
</table>