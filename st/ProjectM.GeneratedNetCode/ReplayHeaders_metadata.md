Type: ProjectM.Replays.ReplayHeaders:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Replays.ReplayHeaders/V1

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BA0F50
		Ram Offset 0x181ba1b50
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
		File Offset 0x01BA0D20
		Ram Offset 0x181ba1920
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
		File Offset 0x01BA10D0
		Ram Offset 0x181ba1cd0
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
		File Offset 0x01BA17E0
		Ram Offset 0x181ba23e0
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
		File Offset 0x00E9E290
		Ram Offset 0x180e9ee90
		Virtual Method Slot: 65535

	Method: WriteReplayHeader:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01BA1900
		Ram Offset 0x181ba2500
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
		File Offset 0x01BA13E0
		Ram Offset 0x181ba1fe0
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
		File Offset 0x01BA1210
		Ram Offset 0x181ba1e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayReader
			Type: System.IO.BinaryReader
			Default Value: 
		Parameter 1:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 