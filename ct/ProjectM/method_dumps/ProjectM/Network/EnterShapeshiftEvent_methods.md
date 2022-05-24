Type: EnterShapeshiftEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EnterShapeshiftEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Boolean exitOnSameForm = this.ExitOnSameForm

		netBuffer.Write(exitOnSameForm) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.EnterShapeshiftEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Shapeshift = int32

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.ExitOnSameForm = boolean
		return


