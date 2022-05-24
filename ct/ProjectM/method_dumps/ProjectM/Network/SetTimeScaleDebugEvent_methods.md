Type: SetTimeScaleDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetTimeScaleDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetTimeScaleDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()
		this.TimeScale = single
		return


