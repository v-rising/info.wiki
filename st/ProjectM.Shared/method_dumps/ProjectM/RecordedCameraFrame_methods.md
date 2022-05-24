Type: RecordedCameraFrame


	Generated Pseudocode:

	Declaring Type: ProjectM.RecordedCameraFrame
	static System.Void Serialize(System.IO.BinaryWriter writer, ProjectM.RecordedCameraFrame data)

		writer.Write()
		  = data.

		writer.Write()
		  = data.

		writer.Write()

		writer.Write()
		System.Single single = data.Forward.y

		writer.Write(single) //(Single value)
		System.Single single2 = data.Forward.z

		writer.Write(single2) //(Single value)

		writer.Write()
		System.Single single3 = data.Up.y

		writer.Write(single3) //(Single value)
		System.Single single4 = data.Up.z

		writer.Write(single4) //(Single value)

		writer.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecordedCameraFrame
	static ProjectM.RecordedCameraFrame Deserialize(System.IO.BinaryReader reader)

		System.Single single = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single2 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single3 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single4 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single5 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single6 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single7 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single8 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		System.Single single9 = ProjectM.BinaryReaderExtensions.ReadFloat32()

		[instruction error - managed method being called is null]
		reader. = single
		reader.m_stream = single5
		reader.m_decoder = single9
		return reader
		throw new System.NullReferenceException()


