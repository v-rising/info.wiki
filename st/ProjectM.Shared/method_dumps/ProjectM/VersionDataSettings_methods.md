Type: VersionDataSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.VersionDataSettings
	System.Void .ctor()
		this.NetworkVersion = 18446744073709551615
		ulong local1 = 0
		System.String defaultPath = ProjectM.VersionDataSettings.DefaultPath

		base..ctor(defaultPath, True, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VersionDataSettings
	static System.Void .cctor()
		ulong local0 = 0

		System.String dataPath = UnityEngine.Application.dataPath

		System.String string = System.IO.Path.Combine(dataPath, "VersionDataSettings") //(String path1, String path2)
		ProjectM.VersionDataSettings.DefaultPath = string


