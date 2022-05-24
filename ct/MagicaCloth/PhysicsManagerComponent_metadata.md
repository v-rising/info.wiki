Type: MagicaCloth.PhysicsManagerComponent:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Field: componentSet
		Type: System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: dataUpdateParticleSet
		Type: System.Collections.Generic.HashSet`1<MagicaCloth.ParticleComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: get_ComponentCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C9930
		Ram Offset 0x1836cab30
		Virtual Method Slot: 65535

	Method: ComponentAction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C9310
		Ram Offset 0x1836ca510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: act
			Type: System.Action`1<MagicaCloth.CoreComponent>
			Default Value: 
	Method: UpdateComponentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C96F0
		Ram Offset 0x1836ca8f0
		Virtual Method Slot: 65535

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C92B0
		Ram Offset 0x1836ca4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C9610
		Ram Offset 0x1836ca810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: ReserveDataUpdateParticleComponent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x036C9690
		Ram Offset 0x1836ca890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.ParticleComponent
			Default Value: 
	Method: DataUpdateParticleComponent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x036C9490
		Ram Offset 0x1836ca690
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C9870
		Ram Offset 0x1836caa70
		Virtual Method Slot: 65535
