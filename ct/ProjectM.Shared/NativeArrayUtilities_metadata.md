Type: NativeArrayUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: ClearTileArrayBounds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02997000
		Ram Offset 0x182998200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: arrayBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 2:
			Name: arraySize
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: CopyWithinBounds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02997E30
		Ram Offset 0x182999030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: src
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: dst
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 2:
			Name: arrayBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: arraySize
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: CopyArrayArea:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02997A40
		Ram Offset 0x182998c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: src
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 1:
			Name: srcStart
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: srcArraySize
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 3:
			Name: dst
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
		Parameter 4:
			Name: dstStart
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 5:
			Name: dstArraySize
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 6:
			Name: copyAreaSize
			Type: Unity.Mathematics.int2
			Default Value: 