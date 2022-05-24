Type: ProjectM.RecordedCameraFrame:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Forward
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Up
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x18
		Has Default: False

	Field: KeyFrameTime
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BD7330
		Ram Offset 0x182bd8530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.RecordedCameraFrame
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.RecordedCameraFrame
		File Offset 0x02BD7230
		Ram Offset 0x182bd8430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 