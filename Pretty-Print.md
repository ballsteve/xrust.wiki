# Pretty Printing

"Pretty printing" makes a document easier for humans to read. It nicely indents all of the elements in a document.

For example, this document:

`<Test><data><a>AAA</a><b>BBB</b></data><data><a>AAA</a><b>BBB</b></data></Test>`

is transformed into:

```XML
<Test>
  <data>
    <a>AAA</a>
    <b>BBB</b>
  </data>
  <data>
    <a>AAA</a>
    <b>BBB</b>
  </data>
</Test>
```

The XSL stylesheet to do this is a variation on the [identity XSL stylesheet](IdentityXSLT). It does two additional things:

1. Strip whitespace from the source document
1. Indent the output

The XSL stylesheet looks like this:

```XSLT
<xsl:stylesheet version='1.0'
  xmlns:xsl='http://www.w3.org/1999/XSL/Transform'>

  <xsl:output indent='yes'/>
  <xsl:strip-space elements='*'/>

  <xsl:template match="*|@*">
    <xsl:copy>
      <xsl:apply-templates select="@*|node()"/>
    </xsl:copy>
  </xsl:template>
</xsl:stylesheet>
```
