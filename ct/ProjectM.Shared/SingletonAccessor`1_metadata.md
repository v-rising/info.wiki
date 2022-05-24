Type: SingletonAccessor`1:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: _SingletonQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: SingletonAccessor`1<T>
		File Offset 0x0216A9F0
		Ram Offset 0x18216bbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: HasSingleton:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0216B500
		Ram Offset 0x18216c700
		Virtual Method Slot: 65535

	Method: GetSingleton:
		Accessibility: Public
		Return Type: T
		File Offset 0x0216AF10
		Ram Offset 0x18216c110
		Virtual Method Slot: 65535

	Method: GetSingletonEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0216AD00
		Ram Offset 0x18216bf00
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0216ACF0
		Ram Offset 0x18216bef0
		Virtual Method Slot: 4
