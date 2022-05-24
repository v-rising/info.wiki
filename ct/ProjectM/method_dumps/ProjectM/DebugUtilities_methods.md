Type: DebugUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugUtilities
	static System.String GetDumpFilePath(System.String name)
		ulong local2 = 0

		System.String tempPath = System.IO.Path.GetTempPath()
		ulong local4 = 0

		System.DateTime now = System.DateTime.Now

		System.String string = .ToString("-yyMMdd_HHmmss") //(String format)

		System.String string2 = System.String.Concat(name, string) //(String str0, String str1)

		System.String string3 = System.IO.Path.Combine(tempPath, string2) //(String path1, String path2)

		System.String string4 = System.IO.Path.ChangeExtension(string3, ".txt") //(String path, String extension)

		System.Boolean boolean = System.IO.File.Exists(string4) //(String path)

		if (boolean != False)
		    System.UInt64 local17 = local15 + 1

		    if (local15 < 10)

		        System.String string5 = .ToString()

		        System.String string6 = System.String.Concat(string3, string5) //(String str0, String str1)

		        System.String string7 = System.IO.Path.ChangeExtension(string6, ".txt") //(String path, String extension)

		        System.Boolean boolean2 = System.IO.File.Exists(string7) //(String path)

		        if (boolean2 == False)
		        endif
                
		        return string4


