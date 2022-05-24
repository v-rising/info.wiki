Type: ProjectM.ClientDebugSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Static Field: DefaultPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: SCREENSHAKE_MIN
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: SCREENSHAKE_MAX
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: LocalPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: EnableLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RevealedMap
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D20460
		Ram Offset 0x182d21660
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D20350
		Ram Offset 0x182d21550
		Virtual Method Slot: 65535
