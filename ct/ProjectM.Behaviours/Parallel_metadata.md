Type: ProjectM.Behaviours.Parallel:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SuccessCount
		Type: ProjectM.Behaviours.PrivateField`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FailCount
		Type: ProjectM.Behaviours.PrivateField`1<System.Int32>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Terminated
		Type: ProjectM.Behaviours.PrivateField`1<System.Boolean>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SuccessPolicy
		Type: ProjectM.Behaviours.ParallelPolicy
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FailPolicy
		Type: ProjectM.Behaviours.ParallelPolicy
		Offset in Defining Type: 0x10
		Has Default: False
