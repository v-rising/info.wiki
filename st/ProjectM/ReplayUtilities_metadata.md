Type: ProjectM.Replays.ReplayUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: EXTENSION
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: .clientreplay

	Static Field: REPLAY_FILES_REGEX
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: [0-9]{6}-[0-9]{6}\.clientreplay

	Static Field: MAX_NUM_OF_REPLAYS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: MAX_REPLAY_LENGTH_SEC
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3600

	Static Field: HEADER_BUFFER_MAX_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1024

	Static Field: MAX_NUM_OF_EVENTS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 216000

	Static Field: MAX_NUM_OF_INPUT_EVENTS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 216000

	Static Field: MAX_NUM_OF_SNAPSHOTS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 720

	Method: GetSaveFolder:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A05B70
		Ram Offset 0x184a06770
		Virtual Method Slot: 65535

	Method: GetReplayFilesInSaveFolder:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x04A05AA0
		Ram Offset 0x184a066a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
