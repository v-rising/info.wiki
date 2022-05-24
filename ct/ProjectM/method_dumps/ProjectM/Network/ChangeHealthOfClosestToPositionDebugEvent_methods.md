Type: ChangeHealthOfClosestToPositionDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeHealthOfClosestToPositionDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Amount = int32

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()
		this.Position = single
		this.Position.y = single2
		return


