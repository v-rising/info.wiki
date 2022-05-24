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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_StudioManager:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Fmod.StudioManager
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BB20A0
		Ram Offset 0x184bb2ca0
		Virtual Method Slot: 5

	Method: InitSoftwareFormat:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BB1860
		Ram Offset 0x184bb2460
		Virtual Method Slot: 65535

	Method: InitializeSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BB1C20
		Ram Offset 0x184bb2820
		Virtual Method Slot: 65535

	Method: SetDriver:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BB2520
		Ram Offset 0x184bb3120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setDriverGuid
			Type: System.Guid
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BB2290
		Ram Offset 0x184bb2e90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BB2360
		Ram Offset 0x184bb2f60
		Virtual Method Slot: 13

	Method: GetPrintableSoundState:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BB1330
		Ram Offset 0x184bb1f30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB2790
		Ram Offset 0x184bb3390
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
