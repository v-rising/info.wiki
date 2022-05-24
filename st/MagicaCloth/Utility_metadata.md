Type: MagicaReductionMesh.Utility:
	Base Class: 
		System.Object

	Interfaces:

	Method: PackPair:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01A8F620
		Ram Offset 0x181a90220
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
		File Offset 0x01A8F940
		Ram Offset 0x181a90540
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
		File Offset 0x01A8F7D0
		Ram Offset 0x181a903d0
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
		File Offset 0x01A8F980
		Ram Offset 0x181a90580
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
		File Offset 0x01A8F640
		Ram Offset 0x181a90240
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
		File Offset 0x01A8F950
		Ram Offset 0x181a90550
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
		File Offset 0x01A8F600
		Ram Offset 0x181a90200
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
		File Offset 0x01A8F920
		Ram Offset 0x181a90520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt32
			Default Value: 
	Method: Unpack16Low:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FEAF90
		Ram Offset 0x180febb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt32
			Default Value: 
	Method: Pack32:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x01A8F610
		Ram Offset 0x181a90210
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
		File Offset 0x01A8F930
		Ram Offset 0x181a90530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt64
			Default Value: 
	Method: Unpack32Low:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0076A580
		Ram Offset 0x18076b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pack
			Type: System.UInt64
			Default Value: 
	Method: CalcFinalDataWorldPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8E460
		Ram Offset 0x181a8f060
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
		File Offset 0x01A8D690
		Ram Offset 0x181a8e290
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
		File Offset 0x01A8F320
		Ram Offset 0x181a8ff20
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
