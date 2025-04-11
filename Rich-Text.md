All widgets except TextBox do support [FontStashSharp rich text syntax](https://github.com/FontStashSharp/FontStashSharp/wiki/Rich-Text).

I.e. if we take following MML:
```xml
<Project>
  <Panel>
    <Label Text="/c[red]First /cd/tuline/n/c[blue]/tdSecond /cd/tsLine" HorizontalAlignment="Center" VerticalAlignment="Center" />
  </Panel>
</Project>
```
It would be rendered:

![image](https://user-images.githubusercontent.com/1057289/188290176-32465fca-5453-4ba1-8aa1-669ed22a4414.png)

Or if we take MML:
```xml
<Project>
  <Panel>    
   <TextButton Text="E=mc/v[-8]2/n/vdMass–energy equivalence." HorizontalAlignment="Center" VerticalAlignment="Center"/>
  </Panel>
</Project>
```

It would result in:

![image](https://user-images.githubusercontent.com/1057289/188290196-56f9fbd4-67ed-436b-9924-6c04a790bbda.png)

If we want to use commands that require external resources('/f' and '/i'), then we would need to set RichTextDefaults.FontResolver and RichTextDefaults.ImageResolver.

However there are special rules for the rtf resource resolving when using MyraPad. It requires resources to be either available in the same folder as the edited xmmp file. Or the resource folder path must be specified in the attribute DesignerRtfAssetsPath of the root tag Project. The resource folder path could be either absolute or relative to the location of the edited xmmp.

I.e. if we load following MML in the MyraPad:
```xml
<Project DesignerRtfAssetsPath="../../../tiles/releases/Nov-2015/dngn/trees">
  <Project.ExportOptions />
  <Panel>
    <TabControl HorizontalAlignment="Center" VerticalAlignment="Center" Height="260" GridRow="1">
      <TabItem Text="/i[mangrove1.png] /v[8]First Tab" />
      <TabItem Text="/i[mangrove2.png] /v[8]/tsSecond Tab" />
      <TabItem Text="/i[mangrove3.png] /v[8]/tuThird Tab" />
    </TabControl>
  </Panel>
</Project>
```

It would render following(assuming we have corresponding images mangrove*.png in the corresponding folder):
![image](https://user-images.githubusercontent.com/1057289/188290425-61718942-e40a-464f-be90-116f04840ed5.png)

The '/f' command parameter must be passed in form 'fontFileName, size'.

I.e. if we load following MML:
```xml
<Project DesignerRtfAssetsPath="C:\Windows\Fonts">
  <Project.ExportOptions />
  <Panel>
    <Label Text="Text in default font./n/f[arialbd.ttf, 24]Bold and smaller font. /f[ariali.ttf, 48]Italic and larger font./n/fdBack to the default font." HorizontalAlignment="Center" VerticalAlignment="Center" />
  </Panel>
</Project>
```

It would render following:
![image](https://user-images.githubusercontent.com/1057289/188290507-6c4c20d6-e098-4a78-801a-84ae4695a212.png)

  **Note**. Above resource resolving rules work only in the MyraPad. The property DesignerRtfAssetsPath is ignored in the run-time. Thus its developer responsibility to set RichTextDefaults.FontResolver and RichTextDefaults.ImageResolver, if they want to use external resources in the rich text during the run-time.
