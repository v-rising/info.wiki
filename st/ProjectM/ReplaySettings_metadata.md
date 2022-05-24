Type: ProjectM.ReplaySettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Static Field: SETTINGS_PATH
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Path
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Width
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Height
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Framerate
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: VideoBitrate
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: EncodeAudio
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AudioBitrate
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: Uncompressed
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: VideoLength
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A05A00
		Ram Offset 0x184a06600
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A05930
		Ram Offset 0x184a06530
		Virtual Method Slot: 65535
