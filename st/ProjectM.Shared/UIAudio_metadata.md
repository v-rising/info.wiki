Type: ProjectM.Audio.UIAudio:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _DefaultWorld
		Type: Unity.Entities.World
		Offset in Defining Type: 0x3000C
		Has Default: False

	Method: GetDefaultWorld:
		Accessibility: Private
		Return Type: Unity.Entities.World
		File Offset 0x00FDEB60
		Ram Offset 0x180fdf760
		Virtual Method Slot: 65535

	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDED20
		Ram Offset 0x180fdf920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
		Parameter 1:
			Name: soundType
			Type: ProjectM.UISoundType
			Default Value: 
	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDF1C0
		Ram Offset 0x180fdfdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
		Parameter 2:
			Name: soundType
			Type: ProjectM.UISoundType
			Default Value: 
	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDEBF0
		Ram Offset 0x180fdf7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodEvent
			Type: Stunlock.Fmod.FmodEvent
			Default Value: 
	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDEF60
		Ram Offset 0x180fdfb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodGuid
			Type: Stunlock.Fmod.FmodEventGuid
			Default Value: 
	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDF070
		Ram Offset 0x180fdfc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: fmodGuid
			Type: Stunlock.Fmod.FmodEventGuid
			Default Value: 