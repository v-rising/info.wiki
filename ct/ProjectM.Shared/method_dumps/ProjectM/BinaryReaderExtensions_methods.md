Type: BinaryReaderExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.BinaryReaderExtensions
	static System.Single ReadFloat32(System.IO.BinaryReader reader)

		System.UInt32 uInt32 = reader.ReadUInt32()
		return uInt32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BinaryReaderExtensions
	static System.Double ReadFloat64(System.IO.BinaryReader reader)

		System.UInt64 uInt64 = reader.ReadUInt64()
		return 
		throw new System.NullReferenceException()


