Type: PurchaseProgressionUnlock


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PurchaseProgressionUnlock
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PurchaseProgressionUnlock
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGUID = int32
		return


