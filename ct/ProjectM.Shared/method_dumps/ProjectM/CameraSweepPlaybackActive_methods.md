Type: CameraSweepPlaybackActive


	Generated Pseudocode:

	Declaring Type: ProjectM.CameraSweepPlaybackActive
	static System.Void Serialize(System.IO.BinaryWriter writer, ProjectM.CameraSweepPlaybackActive data)
		  = data.

		writer.Write()
		  = data.

		writer.Write()
		  = data.
		System.Boolean syncToReplay = data.SyncToReplay

		writer.Write(syncToReplay) //(Boolean value)
		  = data.

		ProjectM.RecordedCameraFrame.Serialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CameraSweepPlaybackActive
	static ProjectM.CameraSweepPlaybackActive Deserialize(System.IO.BinaryReader reader)
		ulong local1 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		ProjectM.RecordedCameraFrame recordedCameraFrame = ProjectM.RecordedCameraFrame.Deserialize()
		System.Single single = recordedCameraFrame.Forward.y
		System.Single single2 = recordedCameraFrame.Up.z
		reader. = local2
		reader.m_stream = local4
		reader.m_decoder = 0
		reader.m_singleChar = 0
		return reader
		throw new System.NullReferenceException()


