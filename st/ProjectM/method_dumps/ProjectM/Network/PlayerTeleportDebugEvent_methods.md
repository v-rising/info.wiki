Type: PlayerTeleportDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayerTeleportDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayerTeleportDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Position = single
		this.Position.y = single2
		this.Target = int32
		return


