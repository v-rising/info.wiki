Type: ProjectM.SharedComponentAccessManager`1:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: _SharedComponents
		Type: System.Collections.Generic.List`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Indexes
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ComponentsByIndex
		Type: Unity.Collections.NativeHashMap`2<System.Int32,T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _JobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DDFAF0
		Ram Offset 0x184de06f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DDF8D0
		Ram Offset 0x184de04d0
		Virtual Method Slot: 4

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DDF960
		Ram Offset 0x184de0560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateSharedComponentCollection
			Type: System.Boolean
			Default Value: True
	Method: GetAccessor:
		Accessibility: Public
		Return Type: ProjectM.SharedComponentAccessor`1<T>
		File Offset 0x04DDF910
		Ram Offset 0x184de0510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: AddJobDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DDF890
		Ram Offset 0x184de0490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 