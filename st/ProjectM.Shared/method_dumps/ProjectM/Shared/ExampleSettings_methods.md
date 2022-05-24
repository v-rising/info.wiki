Type: ExampleSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ExampleSettings
	System.Void .ctor(System.String path)
		this.ServerName = "ProjectM Server"
		this.ServerRegion = "eu-central"
		this.BindAddress = "0.0.0.0"
		this.ListenPort = 9876
		this.MaxUsers = 120
		this.MaxConnections = 80
		this.SaveGameName = "server01"
		this.SaveGamePath = ""
		this.SaveCount = 8
		this.AdminOnlyDebugEvents = True
		System.Collections.Generic.List`1<ProjectM.Shared.ConnectionData> list = new System.Collections.Generic.List`1<ProjectM.Shared.ConnectionData>()

		list..ctor()
		this.ConnectionList = list

		base..ctor(path, True, True) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ExampleSettings
	System.Void .ctor(System.String path, System.Boolean loadDefault)
		this.ServerName = "ProjectM Server"
		this.ServerRegion = "eu-central"
		this.BindAddress = "0.0.0.0"
		this.ListenPort = 9876
		this.MaxUsers = 120
		this.MaxConnections = 80
		this.SaveGameName = "server01"
		this.SaveGamePath = ""
		this.SaveCount = 8
		this.AdminOnlyDebugEvents = True
		System.Collections.Generic.List`1<ProjectM.Shared.ConnectionData> list = new System.Collections.Generic.List`1<ProjectM.Shared.ConnectionData>()

		list..ctor()
		this.ConnectionList = list
		ulong local4 = 0

		base..ctor(path, loadDefault, local4) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return


