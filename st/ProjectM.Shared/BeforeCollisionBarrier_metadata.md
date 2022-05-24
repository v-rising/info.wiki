Type: ProjectM.BeforeCollisionBarrier:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _JobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x18
		Has Default: False

	Method: AddPhysicsJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB1F10
		Ram Offset 0x180fb2b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: physicsJob
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FB1F50
		Ram Offset 0x180fb2b50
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
