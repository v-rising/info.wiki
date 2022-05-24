Type: ChangeDurabilityDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeDurabilityDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Single amount = this.Amount

		netBuffer.Write(amount) //(Single source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ChangeDurabilityDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.EquipmentType = int32

		System.Single single = netBuffer.ReadFloat()
		this.Amount = single
		return


