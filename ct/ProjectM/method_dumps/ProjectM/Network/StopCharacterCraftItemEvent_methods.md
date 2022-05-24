Type: StopCharacterCraftItemEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StopCharacterCraftItemEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.StopCharacterCraftItemEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.RecipeGuid = int32
		return


