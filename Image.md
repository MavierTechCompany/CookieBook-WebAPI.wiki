### About
This class is a base class for: [UserImage](UserImage).

### Properties
<table>
<tr>
<th>Type</th>
<th>Name</th>
<th>Description</th>
</tr>

<tr>
<td>int</td>
<td>Id</td>
<td>This is an id for given entity/object. Id is unique.</td>
</tr>

<tr>
<td>string</td>
<td>ImageContent</td>
<td>This is a content of the image. Content is intended for display to other users. Content is encoded as Base64 format.</td>

<tr>
<td>DateTime</td>
<td>CreatedAt</td>
<td>This is the date and time when the image was created. It is set during image uploading.</td>
</tr>

<tr>
<td>DateTime</td>
<td>UpdatedAt</td>
<td>This is the date and time when the image was updated. It is set during creation for the first time. Each image update operation refreshes this property.</td>
</tr>
</table>