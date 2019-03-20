Hi All, Today I’m going to share how to create a bundle, add items and start the workflow automatically on page creation. From my experience, most of the customer prefers this feature.

We will do it through the event system. But before that, we need to do some preparation for that.

To achieve this I have used one Editorial schema and one Embedded Schema which will contain the mapping between structure group ids and bundle schema id. You can consider this mapping through the app.config file as well. But I prefer to handle it through component to avoid code deployment in case of any changes we need to do on the mapping configuration in the future.

<!--more-->

Here are the schema details –

<strong><u>Embedded Schema:</u></strong>
<table>
<tbody>
<tr>
<td width="132"><strong>Name</strong></td>
<td width="492">Structure Group Bundle Schema Mapping</td>
</tr>
<tr>
<td width="132"><strong>Schema Type</strong></td>
<td width="492">Embedded Schema</td>
</tr>
</tbody>
</table>
&nbsp;
<table>
<tbody>
<tr>
<td width="157"><strong>XML Name</strong></td>
<td width="166"><strong>Description</strong></td>
<td width="154"><strong>Type</strong></td>
<td width="146"><strong>Mandatory</strong></td>
</tr>
<tr>
<td width="157">structureGroupIds</td>
<td width="166">Structure Group Id (Separated by ",")</td>
<td width="154">Text</td>
<td width="146">True</td>
</tr>
<tr>
<td width="157">bundleSchemaId</td>
<td width="166">Bundle Schema Id</td>
<td width="154">Text</td>
<td width="146">True</td>
</tr>
</tbody>
</table>
&nbsp;

<strong><u>Editorial Schema:</u></strong>
<table>
<tbody>
<tr>
<td width="132"><strong>Name</strong></td>
<td width="492">Bundle Configuration</td>
</tr>
<tr>
<td width="132"><strong>Schema Type</strong></td>
<td width="492">Schema</td>
</tr>
</tbody>
</table>
&nbsp;
<table>
<tbody>
<tr>
<td width="138"><strong>XML Name</strong></td>
<td width="192"><strong>Description</strong></td>
<td width="141"><strong>Type</strong></td>
<td width="76"><strong>Mandatory</strong></td>
<td width="76"><strong>Allow Multiple</strong></td>
</tr>
<tr>
<td width="138">folderId</td>
<td width="192">Folder Id (Bundle will be created under this folder id)</td>
<td width="141">Text</td>
<td width="76">True</td>
<td width="76">False</td>
</tr>
<tr>
<td width="138">structureGroupBundleSchemaMapping</td>
<td width="192">A mapping between Structure Group And Bundle Schema</td>
<td width="141">Embedded

(Structure Group Bundle Schema Mapping)</td>
<td width="76">True</td>
<td width="76">True</td>
</tr>
</tbody>
</table>
&nbsp;

<strong><u>Bundle Schema:</u></strong>
<table>
<tbody>
<tr>
<td width="180"><strong>Name</strong></td>
<td width="444">Bundle Schema For Task Process</td>
</tr>
<tr>
<td width="180"><strong>Schema Type</strong></td>
<td width="444">Bundle Schema</td>
</tr>
<tr>
<td width="180"><strong>Associated Bundle Process</strong></td>
<td width="444">Task Process</td>
</tr>
</tbody>
</table>
<strong> </strong>

Once schemas are ready, you need to create that mapping component. Here is a sample one for reference –

<a href="https://justsayantan.files.wordpress.com/2019/03/1.jpg"><img class=" wp-image-770 alignnone" src="https://justsayantan.files.wordpress.com/2019/03/1.jpg" alt="" width="340" height="283" /></a>

<strong><u>Code Functionality:-</u></strong>
<ul>
 	<li>Event system code will read the content of this component and create a list of Mapping.</li>
 	<li>If repository id of the newly created page belongs to any of the structure group id lists, then it will create a bundle based on the corresponding bundle schema into the provided folder id.</li>
 	<li>Add that page along with components associated with this page into that bundle.</li>
 	<li>Start the Associated Bundle Process</li>
</ul>
&nbsp;

<strong><u>Code Walkthrough:</u></strong>

Here is the Class Library project.

<a href="https://justsayantan.files.wordpress.com/2019/03/2.png"><img class="size-full wp-image-771 alignnone" src="https://justsayantan.files.wordpress.com/2019/03/2.png" alt="" width="333" height="156" /></a>

Added only tcmid of the configuration component in the app.config file.

<a href="https://justsayantan.files.wordpress.com/2019/03/3.jpg"><img class="size-full wp-image-772 alignnone" src="https://justsayantan.files.wordpress.com/2019/03/3.jpg" alt="" width="531" height="108" /></a>

Below method helps to read the configuration component and assign those values into the model  –

<a href="https://justsayantan.files.wordpress.com/2019/03/4.jpg"><img class="size-full wp-image-773 alignnone" src="https://justsayantan.files.wordpress.com/2019/03/4.jpg" alt="" width="624" height="477" /></a>

Now based on this data it will determine the bundle schema.

Using that schema the code will create a Bundle, add pages and components into it (You can make it as configurable through the app.config file) and start the bundle process –

<a href="https://justsayantan.files.wordpress.com/2019/03/5.jpg"><img class="size-full wp-image-774 alignnone" src="https://justsayantan.files.wordpress.com/2019/03/5.jpg" alt="" width="624" height="410" /></a>

I have already uploaded the source code into GitHub. Check <a href="https://github.com/justsayantan/Tridion.Events.For.BundleCreation">this link</a> to download the source code.

<em><u>Here is the Deployment Procedure:</u></em>
<ul>
 	<li>Build the project.</li>
 	<li>Deploy the dll and config file under the &lt;Tridion-Home&gt;\bin folder.</li>
 	<li>Add the entry of the dll into the ContentManager.config file and restart the Tridion services.</li>
</ul>
That's all. Hope you like it.