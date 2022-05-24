Type: ProjectM.Shared.RotateArrayJob`1:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJob

	Field: Array
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ArrayDimensions
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Rotation
		Type: ProjectM.Terrain.OrthogonalRotation
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5FA90
		Ram Offset 0x181c60c90
		Virtual Method Slot: 4

	Method: RotateArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C61A90
		Ram Offset 0x181c62c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: arrayDimensions
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
	Method: Rotate90:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C611E0
		Ram Offset 0x181c623e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: arrayDimensions
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Rotate270:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C60720
		Ram Offset 0x181c61920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: arrayDimensions
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Rotate180:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C601F0
		Ram Offset 0x181c613f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: arrayDimensions
			Type: Unity.Mathematics.int2
			Default Value: 