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
		File Offset 0x049A2150
		Ram Offset 0x1849a2d50
		Virtual Method Slot: 4

	Method: RotateArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A4150
		Ram Offset 0x1849a4d50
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
		File Offset 0x049A38A0
		Ram Offset 0x1849a44a0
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
		File Offset 0x049A2DE0
		Ram Offset 0x1849a39e0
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
		File Offset 0x049A28B0
		Ram Offset 0x1849a34b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: arrayDimensions
			Type: Unity.Mathematics.int2
			Default Value: 