### About
This class represents user image in the system. It inherits from the [Image](Image) class.

### Properties
This class has all properties from [Image](Image) class and the ones listed below.

<table>
<tr>
<th>Type</th>
<th>Name</th>
<th>Description</th>
</tr>

<tr>
<td>int?</td>
<td>UserRef</td>
<td>This is a user's foreign key. If null, then there is no relation between user and image.</td>
</tr>

<tr>
<td>User</td>
<td>User</td>
<td>This is a navigation property for the Entity Framework Core. It represents the user of the given image.</td>
</tr>
</table>