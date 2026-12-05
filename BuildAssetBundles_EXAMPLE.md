The following example C# code can be reused as-is in your Unity project to allow for building the project from the command line. Just make sure the file is in an Editor folder:

```csharp
using System.IO;
using UnityEditor;
using UnityEngine;

public static class BuildAssetBundles
{
    public static void BuildFromCommandLine()
    {
        string[] args = System.Environment.GetCommandLineArgs();

        string targetArg = GetArg(args, "-bundleTarget") ?? "StandaloneWindows64";
        string outputPath = GetArg(args, "-bundleOutput") ?? "AssetBundles";

        if (!System.Enum.TryParse(targetArg, out BuildTarget target))
            throw new System.Exception($"Invalid BuildTarget: {targetArg}");

        if (!Directory.Exists(outputPath))
            Directory.CreateDirectory(outputPath);

        AssetDatabase.Refresh();
        
        var manifest = BuildPipeline.BuildAssetBundles(
            outputPath,
            BuildAssetBundleOptions.ChunkBasedCompression,
            target
        );

        if (manifest == null)
            throw new System.Exception("AssetBundle build failed.");

        Debug.Log($"AssetBundles built to '{outputPath}' for {target}");
    }

    private static string GetArg(string[] args, string name)
    {
        int index = System.Array.IndexOf(args, name);
        if (index >= 0 && index < args.Length - 1)
            return args[index + 1];

        return null;
    }
}
```