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
		File Offset 0x02F00640
		Ram Offset 0x182f01840
		Virtual Method Slot: 5

	Method: AddChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F004E0
		Ram Offset 0x182f016e0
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
		File Offset 0x02F00770
		Ram Offset 0x182f01970
		Virtual Method Slot: 13

	Method: SetComponentAndAddIfMissing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CF9FA0
		Ram Offset 0x182cfb1a0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
