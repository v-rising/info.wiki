Type: PersistenceHeaderMetadata


	Generated Pseudocode:

	Declaring Type: ProjectM.PersistenceHeaderMetadata
	static ProjectM.PersistenceHeaderMetadata/DeserializationResult Deserialize(Stunlock.Network.NetBufferIn& headerBuffer, ProjectM.PersistenceHeaderMetadata& data)
		ulong local2 = 0
		data.SerializationFormatVersion = local2
		data.GameVersion = local2
		data.GameVersion.Revision = local2
		data.PrefabConversionMethod = local2

		System.Int32 int32 = headerBuffer.ReadInt32()
		data.SerializationFormatVersion = int32

		if (int32 == 4)

		    System.Int32 int322 = headerBuffer.ReadInt32()
		    data.PersistenceVersion = int322

		    System.Int32 int323 = headerBuffer.ReadInt32()
		    data.GameVersion = int323

		    System.Int32 int324 = headerBuffer.ReadInt32()
		    data.GameVersion.Minor = int324

		    System.Int32 int325 = headerBuffer.ReadInt32()
		    data.GameVersion.Revision = int325

		    System.Int32 int326 = headerBuffer.ReadInt32()
		    data.ApplicationType = int326

		    System.Int32 int327 = headerBuffer.ReadInt32()
		    data.PrefabConversionMethod = int327

		    headerBuffer.ReadPadBits()
		    ulong local18 = 0
		    return local18
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.PersistenceHeaderMetadata
	static System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.PersistenceHeaderMetadata& data)

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		System.Int32 minor = data.GameVersion.Minor

		netBuffer.Write(minor) //(Int32 source)
		System.Int32 revision = data.GameVersion.Revision

		netBuffer.Write(revision) //(Int32 source)

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.WritePadBits()
		return


