Type: MagicaReductionMesh.Utility:
	Base Class: 
		System.Object

	Interfaces:

	Method: PackPair:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0361FF20
		Ram Offset 0x183621120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v1
			Type: System.Int32
			Default Value: 
	Method: UnpackPair:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620230
		Ram Offset 0x183621430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v1
			Type: System.Int32
			Default Value: 
	Method: PackTriple:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x036200D0
		Ram Offset 0x1836212d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v2
			Type: System.Int32
			Default Value: 
	Method: UnpackTriple:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620270
		Ram Offset 0x183621470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: v2
			Type: System.Int32
			Default Value: 
	Method: PackQuater:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0361FF40
		Ram Offset 0x183621140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v2
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: v3
			Type: System.Int32
			Default Value: 
	Method: UnpackQuater:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620240
		Ram Offset 0x183621440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: v2
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: v3
			Type: System.Int32
			Default Value: 
	Method: Pack16:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0361FF00
		Ram Offset 0x183621100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hi
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: low
			Type: System.Int32
			Default Value: 
	Method: Unpack16Hi:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03620220
		Ram Offset 0x183621420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt32
			Default Value: 
	Method: Unpack16Low:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D198D0
		Ram Offset 0x180d1aad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt32
			Default Value: 
	Method: Pack32:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0361FF10
		Ram Offset 0x183621110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hi
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: low
			Type: System.Int32
			Default Value: 
	Method: Unpack32Hi:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x010E4680
		Ram Offset 0x1810e5880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt64
			Default Value: 
	Method: Unpack32Low:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D1B5C0
		Ram Offset 0x180d1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt64
			Default Value: 
	Method: CalcFinalDataWorldPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361ED60
		Ram Offset 0x18361ff60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: final
			Type: MagicaReductionMesh.FinalData
			Default Value: 
		Parameter 1:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 2:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector4>
			Default Value: 
	Method: CalcFinalDataChildWorldPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361DF90
		Ram Offset 0x18361f190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: final
			Type: MagicaReductionMesh.FinalData
			Default Value: 
		Parameter 1:
			Name: meshIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: sposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: snorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 4:
			Name: stanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector4>
			Default Value: 
		Parameter 5:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 6:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 7:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector4>
			Default Value: 
	Method: CalcLocalPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361FC20
		Ram Offset 0x183620e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 2:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector4>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
