Type: ActivateVBloodAbilityEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ActivateVBloodAbilityEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Boolean primarySlot = this.PrimarySlot

		netBuffer.Write(primarySlot) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ActivateVBloodAbilityEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.AbilityGUID = int32

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.PrimarySlot = boolean
		return


