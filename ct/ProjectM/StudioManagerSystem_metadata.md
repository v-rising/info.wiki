Type: ProjectM.Audio.StudioManagerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: <StudioManager>k__BackingField
		Type: Stunlock.Fmod.StudioManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DebugOverlay
		Type: Stunlock.Fmod.FmodDebugOverlayMonoBehaviour
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _IsOverlayEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: PlayMusic
		Type: System.Boolean
		Offset in Defining Type: 0x2A
		Has Default: False

	Method: get_StudioManager:
		Accessibility: Public
		Return Type: Stunlock.Fmod.StudioManager
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_StudioManager:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Fmod.StudioManager
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C1F100
		Ram Offset 0x182c20300
		Virtual Method Slot: 5

	Method: InitSoftwareFormat:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1E8C0
		Ram Offset 0x182c1fac0
		Virtual Method Slot: 65535

	Method: InitializeSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C1EC80
		Ram Offset 0x182c1fe80
		Virtual Method Slot: 65535

	Method: SetDriver:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C1F580
		Ram Offset 0x182c20780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setDriverGuid
			Type: System.Guid
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C1F2F0
		Ram Offset 0x182c204f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C1F3C0
		Ram Offset 0x182c205c0
		Virtual Method Slot: 13

	Method: GetPrintableSoundState:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C1E390
		Ram Offset 0x182c1f590
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C1F7F0
		Ram Offset 0x182c209f0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
