Type: MagicaCloth.MagicaCapsuleCollider:
	Base Class: 
		MagicaCloth.ColliderComponent

	Interfaces:

	Nested Types:
		MagicaCloth.MagicaCapsuleCollider/Axis

	Field: axis
		Type: MagicaCloth.MagicaCapsuleCollider/Axis
		Offset in Defining Type: 0x38
		Has Default: False

	Field: length
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: startRadius
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: endRadius
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x02841DF0
		Ram Offset 0x182842ff0
		Virtual Method Slot: 4

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B203E0
		Ram Offset 0x183b215e0
		Virtual Method Slot: 65535

	Method: DataUpdate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03B1FDE0
		Ram Offset 0x183b20fe0
		Virtual Method Slot: 17

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B201B0
		Ram Offset 0x183b213b0
		Virtual Method Slot: 6

	Method: get_AxisMode:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaCapsuleCollider/Axis
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: set_AxisMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20440
		Ram Offset 0x183b21640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaCapsuleCollider/Axis
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DF00
		Ram Offset 0x182b0f100
		Virtual Method Slot: 65535

	Method: set_Length:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20460
		Ram Offset 0x183b21660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_StartRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0360D9B0
		Ram Offset 0x18360ebb0
		Virtual Method Slot: 65535

	Method: set_StartRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20470
		Ram Offset 0x183b21670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_EndRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0E090
		Ram Offset 0x182b0f290
		Virtual Method Slot: 65535

	Method: set_EndRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20450
		Ram Offset 0x183b21650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: CreateColliderParticleReal:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x03B1FC50
		Ram Offset 0x183b20e50
		Virtual Method Slot: 19

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: GetCapsuleFlag:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x03B20190
		Ram Offset 0x183b21390
		Virtual Method Slot: 65535

	Method: GetLocalDir:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03B202E0
		Ram Offset 0x183b214e0
		Virtual Method Slot: 65535

	Method: GetLocalUp:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03B20330
		Ram Offset 0x183b21530
		Virtual Method Slot: 65535

	Method: GetScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03B20370
		Ram Offset 0x183b21570
		Virtual Method Slot: 65535

	Method: CalcNearPoint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B1F3B0
		Ram Offset 0x183b205b0
		Virtual Method Slot: 18

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: p
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: dir
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: d
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: skinning
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B20420
		Ram Offset 0x183b21620
		Virtual Method Slot: 65535
