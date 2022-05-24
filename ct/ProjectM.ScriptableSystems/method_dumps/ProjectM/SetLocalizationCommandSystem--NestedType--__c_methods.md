Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem/<>c
	static System.Void .cctor()
		ProjectM.SetLocalizationCommandSystem/<>c enumeratorInstance = new ProjectM.SetLocalizationCommandSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.SetLocalizationCommandSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem/<>c
	System.Void <OnCreateConsoleCommands>b__1_0(Engine.Console.ArgumentSuggestionCollection suggestions)
		ulong local2 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string = System.IO.Path.Combine(streamingAssetsPath, "Localization") //(String path1, String path2)

		System.String[] files = System.IO.Directory.GetFiles(string, "*.json") //(String path, String searchPattern)
		ulong local8 = 0
		System.Int32 length = files.Length

		if (local8 < length)
		    System.String string2 = files[local8]

		    System.String fileNameWithoutExtension = System.IO.Path.GetFileNameWithoutExtension(string2) //(String path)

		    System.Boolean boolean = System.String.Equals(fileNameWithoutExtension, "ExportPresets") //(String a, String b)

		    if (boolean == False)

		        suggestions.AddSuggestion(fileNameWithoutExtension) //(String suggestion)
		    endif
            
		    local8 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()


