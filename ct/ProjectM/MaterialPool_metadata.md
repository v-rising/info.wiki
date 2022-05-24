Type: ProjectM.Sequencer.MaterialPool:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: NormalMap
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: BaseColorMap
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _MaterialPool
		Type: System.Collections.Generic.Stack`1<UnityEngine.Material>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F003A0
		Ram Offset 0x182f015a0
		Virtual Method Slot: 65535

	Method: GetMaterialCopy:
		Accessibility: Public
		Return Type: UnityEngine.Material
		File Offset 0x02F00260
		Ram Offset 0x182f01460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceMaterial
			Type: UnityEngine.Material
			Default Value: 
	Method: ReturnMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F002C0
		Ram Offset 0x182f014c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: material
			Type: UnityEngine.Material
			Default Value: 
	Method: CopyNormalMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F00130
		Ram Offset 0x182f01330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: UnityEngine.Material
			Default Value: 
		Parameter 1:
			Name: destination
			Type: UnityEngine.Material
			Default Value: 
	Method: CopyBaseMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F00000
		Ram Offset 0x182f01200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: UnityEngine.Material
			Default Value: 
		Parameter 1:
			Name: destination
			Type: UnityEngine.Material
			Default Value: 
	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFFF40
		Ram Offset 0x182f01140
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02F00320
		Ram Offset 0x182f01520
		Virtual Method Slot: 65535
