Type: PersistentComponentMetadata


	Generated Pseudocode:

	Declaring Type: ProjectM.PersistentComponentMetadata
	System.Void Serialize(Stunlock.Network.NetBufferOut& writer)

		writer.Write()
		System.Int32 componentSize = this.ComponentSize

		writer.Write(componentSize) //(Int32 source)
		System.Int32 savedTypeIndex = this.SavedTypeIndex

		writer.Write(savedTypeIndex) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PersistentComponentMetadata
	static ProjectM.PersistentComponentMetadata Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		netBuffer.m_data = 0
		return netBuffer


