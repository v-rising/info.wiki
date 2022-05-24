Type: RepairEquippedItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RepairEquippedItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.RepairEquippedItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.EquipmentType = int32
		return


