Type: ProjectM.Replays.ReplayHeaders:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Replays.ReplayHeaders/V1

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03694EB0
		Ram Offset 0x1836960b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03694C80
		Ram Offset 0x183695e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: header
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
	Method: TryReadGuid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03695030
		Ram Offset 0x183696230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: WriteGuid:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03695740
		Ram Offset 0x183696940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: CreateInitialReplayHeader:
		Accessibility: Assembly
		Return Type: ProjectM.Replays.ReplayHeaders/V1
		File Offset 0x028AC890
		Ram Offset 0x1828ada90
		Virtual Method Slot: 65535

	Method: WriteReplayHeader:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03695860
		Ram Offset 0x183696a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayWriter
			Type: System.IO.BinaryWriter
			Default Value: 
		Parameter 1:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
	Method: TryReadHeader:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x03695340
		Ram Offset 0x183696540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayFullPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
	Method: TryReadHeader:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x03695170
		Ram Offset 0x183696370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayReader
			Type: System.IO.BinaryReader
			Default Value: 
		Parameter 1:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 