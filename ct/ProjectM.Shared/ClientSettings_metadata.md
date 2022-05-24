Type: ProjectM.ClientSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Static Field: DefaultPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: LocalPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: General
		Type: ProjectM.GeneralSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Sound
		Type: ProjectM.SoundSettings
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Interface
		Type: ProjectM.InterfaceSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Field: GameClient
		Type: ProjectM.GameClientSettings
		Offset in Defining Type: 0x38
		Has Default: False

	Field: GraphicSettings
		Type: ProjectM.GraphicsSettings
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D23D60
		Ram Offset 0x182d24f60
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D23C50
		Ram Offset 0x182d24e50
		Virtual Method Slot: 65535
