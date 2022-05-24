Type: ProjectM.Terrain.MapMaker.GaussianBlurJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJob

	Field: Result
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Width
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Height
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Sigma
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Unity.Jobs.IJob.Execute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01813800
		Ram Offset 0x181814400
		Virtual Method Slot: 4

	Method: BoxBlur:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018134E0
		Ram Offset 0x1818140e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: src
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: dst
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 2:
			Name: r
			Type: System.Int32
			Default Value: 
	Method: BoxBlurHorizontal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01812EF0
		Ram Offset 0x181813af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: src
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: dst
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 2:
			Name: r
			Type: System.Int32
			Default Value: 
	Method: BoxBlurTotal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018131E0
		Ram Offset 0x181813de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: src
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: dst
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 2:
			Name: r
			Type: System.Int32
			Default Value: 
	Method: BoxesForGauss:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01813570
		Ram Offset 0x181814170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sigma
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: boxes
			Type: Unity.Collections.NativeArray`1<System.Single>
			Default Value: 