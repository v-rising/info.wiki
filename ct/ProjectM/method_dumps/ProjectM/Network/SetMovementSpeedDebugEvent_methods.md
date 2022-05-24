Type: SetMovementSpeedDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetMovementSpeedDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetMovementSpeedDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadSingle()
		this.Value = single
		return


