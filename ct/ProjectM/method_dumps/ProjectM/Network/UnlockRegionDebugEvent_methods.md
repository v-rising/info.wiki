Type: UnlockRegionDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnlockRegionDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UnlockRegionDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()
		return


