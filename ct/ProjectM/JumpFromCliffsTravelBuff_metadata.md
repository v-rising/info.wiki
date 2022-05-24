Type: ProjectM.JumpFromCliffsTravelBuff:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: StartPositionServer
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: StartPositionClient
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: EndPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Height
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxSearchAngle
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LengthPerHeightCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: LengthPerSpeedCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x428
		Has Default: False

	Field: TimePerHeightCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x824
		Has Default: False
