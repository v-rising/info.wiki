Type: ReplayUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayUtilities
	static System.String GetSaveFolder()
		ulong local0 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ClientReplays") //(String path1, String path2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayUtilities
	static System.String[] GetReplayFilesInSaveFolder()
		ulong local0 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ClientReplays") //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string) //(String path)

		if (boolean != False)

		    System.String[] files = System.IO.Directory.GetFiles(string, "*.clientreplay") //(String path, String searchPattern)
		    return files
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayUtilities
	System.Void .ctor()

		base..ctor()
		return


