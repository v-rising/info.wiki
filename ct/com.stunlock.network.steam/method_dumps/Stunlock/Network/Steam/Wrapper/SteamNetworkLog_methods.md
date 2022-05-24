Type: SteamNetworkLog


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkLog
	static System.Void Exception(System.String message, System.Exception e)

		if (e != 0)

		    System.String string = e.ToString()

		    System.String string2 = System.String.Concat(message, " ", string) //(String str0, String str1, String str2)
		endif
        

		UnityEngine.Debug.LogError(message) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkLog
	static System.Void Error(System.String message)

		UnityEngine.Debug.LogError(message) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkLog
	static System.Void Warning(System.String message)

		UnityEngine.Debug.LogWarning(message) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetworkLog
	static System.Void Info(System.String message)

		UnityEngine.Debug.Log(message) //(Object message)
		return


