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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: get_ComponentCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01BFBCD0
		Ram Offset 0x181bfc8d0
		Virtual Method Slot: 65535

	Method: ComponentAction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFB6B0
		Ram Offset 0x181bfc2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: act
			Type: System.Action`1<MagicaCloth.CoreComponent>
			Default Value: 
	Method: UpdateComponentStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFBA90
		Ram Offset 0x181bfc690
		Virtual Method Slot: 65535

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFB650
		Ram Offset 0x181bfc250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFB9B0
		Ram Offset 0x181bfc5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: ReserveDataUpdateParticleComponent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01BFBA30
		Ram Offset 0x181bfc630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.ParticleComponent
			Default Value: 
	Method: DataUpdateParticleComponent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01BFB830
		Ram Offset 0x181bfc430
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFBC10
		Ram Offset 0x181bfc810
		Virtual Method Slot: 65535
