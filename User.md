### About
This class represents user in the system. It inherits from the [Account](Account) class.

### Properties
This class has all properties from [Account](Account) class and the ones listed below.

<table>
<tr>
<th>Type</th>
<th>Name</th>
<th>Description</th>
</tr>

<tr>
<td>UInt64/ulong</td>
<td>UserEmail</td>
<td>This is hashcode of the email address provided during registration. Email address is used to distinguish accounts. Email address is unique, but can be changed.</td>
</tr>

<tr>
<td>int?</td>
<td>UserImageId</td>
<td>This is id of the user image. It is used for the relationship. It can be also used to request specific image.</td>
</tr>

<tr>
<td>UserImage</td>
<td>UserImage</td>
<td>This is a navigation property for the Entity Framework Core. It represents the image of the specific user.</td>
</tr>
</table>