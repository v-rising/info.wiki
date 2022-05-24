Type: GameConnectComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.GameConnectComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.String connectString = this.ConnectString
		ulong local5 = 0

		System.Boolean boolean = Stunlock.Network.ConnectAddress.TryParse(connectString, local5) //(String connectURL, ConnectAddress& connectData)

		if (boolean == False)
		    System.String connectString2 = this.ConnectString

		    System.String string = System.String.Concat("Invalid format for Connect Address ", connectString2) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit(connectString) //(String b)
		  = fixedString512.
		connectString. = constant17
		connectString. = local5
		connectString. = constant17
		connectString. = local5
		connectString. = constant17
		connectString. = local5
		connectString. = constant17
		connectString. = local5

		Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		  = fixedString32.

		System.Boolean boolean2 = .AddComponentData<ProjectM.GameConnect>()
		System.String sceneToLoad = this.SceneToLoad

		[instruction error - managed method being called is null]

		if (boolean2 != False)
            goto INSN_18226DEAF
        endif
		System.String sceneToLoad2 = this.SceneToLoad
		ulong local33 = 0

		UnityEngine.SceneManagement.SceneManager.LoadScene(sceneToLoad2, local33) //(String sceneName, LoadSceneMode mode)

		INSN_18226DEAF:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameConnectComponent
	System.Void .ctor()
		this.ConnectString = "SteamIPv4://127.0.0.1:9876"
		this.ShouldHost = True
		this.ServerSaveName = "Default"
		this.HostAddress = ""
		this.HostMaxUsers = 4
		this.HostPort = 0x2694

		base..ctor()
		return


