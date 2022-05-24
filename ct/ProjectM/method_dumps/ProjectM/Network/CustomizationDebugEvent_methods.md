Type: CustomizationDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CustomizationDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Int32 index = this.Index

		netBuffer.Write(index) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CustomizationDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Category = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		this.Index = int322
		return


