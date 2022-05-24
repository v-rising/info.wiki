Type: ServerLoadProgress


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerLoadProgress
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBufferOut)

		netBufferOut.Write()
		System.UInt16 numOfRequested = this.NumOfRequested

		netBufferOut.Write(numOfRequested) //(UInt16 source)
		System.Boolean isLoadingGameData = this.IsLoadingGameData

		netBufferOut.Write(isLoadingGameData) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ServerLoadProgress
	static System.Boolean Deserialize(Stunlock.Network.NetBufferIn& netBufferIn, ProjectM.Network.ServerLoadProgress& serverLoadProgress)
		ulong local3 = 0
		serverLoadProgress.NumOfLoaded = local3
		serverLoadProgress.IsLoadingGameData = local3

		System.UInt16 uInt16 = netBufferIn.ReadUInt16()
		serverLoadProgress.NumOfLoaded = uInt16

		System.UInt16 uInt162 = netBufferIn.ReadUInt16()
		serverLoadProgress.NumOfRequested = uInt162

		System.Boolean boolean = netBufferIn.ReadBoolean()
		serverLoadProgress.IsLoadingGameData = boolean
		return True

		UnityEngine.Debug.LogException()
		ulong local11 = 0
		return local11


