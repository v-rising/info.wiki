Type: SetControlMoveSpeedDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetControlMoveSpeedDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetControlMoveSpeedDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Value = int32
		return


