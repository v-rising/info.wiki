Type: DropItemAtSlotEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DropItemAtSlotEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DropItemAtSlotEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SlotIndex = int32
		return


