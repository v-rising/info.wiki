Type: ChunkPersistenceMetadata


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPersistenceMetadata
	System.Void Serialize(Stunlock.Network.NetBufferOut& writer)

		writer.Write()
		System.Int32 chunkBitSize = this.ChunkBitSize

		writer.Write(chunkBitSize) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPersistenceMetadata
	static ProjectM.ChunkPersistenceMetadata Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Int32 int322 = netBuffer.ReadInt32()
		return int32


