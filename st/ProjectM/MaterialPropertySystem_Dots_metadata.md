Type: ProjectM.Sequencer.MaterialPropertySystem_Dots:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex
		ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry

	Field: _EntitiesAndDataIndex
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ChangeData
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _UsedThisFrame
		Type: System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UsedLastFrame
		Type: System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C2B990
		Ram Offset 0x184c2c590
		Virtual Method Slot: 5

	Method: AddChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C2B830
		Ram Offset 0x184c2c430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: importance
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: change
			Type: ProjectM.Sequencer.ChangeData
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C2BAC0
		Ram Offset 0x184c2c6c0
		Virtual Method Slot: 13

	Method: SetComponentAndAddIfMissing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01258BF0
		Ram Offset 0x1812597f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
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
