Type: SetCloudinessDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetCloudinessDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetCloudinessDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()
		this.Cloudiness = single
		return


