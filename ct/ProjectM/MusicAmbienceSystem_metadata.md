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
		File Offset 0x035D72D0
		Ram Offset 0x1835d84d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D75A0
		Ram Offset 0x1835d87a0
		Virtual Method Slot: 9

	Method: OnVolumeStackUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035D77C0
		Ram Offset 0x1835d89c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeStack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x035D7730
		Ram Offset 0x1835d8930
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
