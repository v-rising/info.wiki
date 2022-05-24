Type: EquipmentToEquipmentTransferEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EquipmentToEquipmentTransferEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()

		netBuffer.Write()
		System.Boolean servantToCharacter = this.ServantToCharacter

		netBuffer.Write(servantToCharacter) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EquipmentToEquipmentTransferEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ToEntity = networkId

		System.Int32 int32 = netBuffer.ReadInt32()
		this.EquipmentType = int32

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.ServantToCharacter = boolean
		return


