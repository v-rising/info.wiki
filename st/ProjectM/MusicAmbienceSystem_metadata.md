Type: ProjectM.Audio.MusicAmbienceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: MusicInstance
		Type: ProjectM.Audio.MusicAmbienceInstance
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: AmbienceInstance
		Type: ProjectM.Audio.MusicAmbienceInstance
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF95D0
		Ram Offset 0x184cfa1d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF98A0
		Ram Offset 0x184cfa4a0
		Virtual Method Slot: 9

	Method: OnVolumeStackUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CF9AC0
		Ram Offset 0x184cfa6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeStack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF9A30
		Ram Offset 0x184cfa630
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
