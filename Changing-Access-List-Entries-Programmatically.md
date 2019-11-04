<body><div><p dir="ltr">The following code snippet shows how to change an access list entry password programmatically in Java. The access entry must first be deleted before the update call in order for the password to be properly updated. The example shown below is for changing a vCenter access list entry.</p>

<pre><code>
final String AUTHCLASS_VC &#61; &#34;com.collation.platform.security.auth.VCAuth&#34;;
String accessEntryName &#61; &#34;myVCenterCredentials&#34;;
DiscoveryAccessEntry vCenter &#61; api.getDiscoveryAccessEntry(AUTHCLASS_VC, accessEntryName);

if (vCenter !&#61; null)
{
    api.deleteDiscoveryAccessEntry(vCenter.getAuthClassName(), vCenter.getName());
    
    String newPassword &#61; &#34;mynewpassword&#34;;
    vCenter.setProperty(DiscoveryAccessEntry.PROPERTY_PASSWORD, newPassword);
    
    DiscoveryAccessEntry updatedDAE &#61; api.updateDiscoveryAccessEntry(vCenter);
}</code></pre></div></body></html>