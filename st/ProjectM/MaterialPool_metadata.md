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
		File Offset 0x04C2B6F0
		Ram Offset 0x184c2c2f0
		Virtual Method Slot: 65535

	Method: GetMaterialCopy:
		Accessibility: Public
		Return Type: UnityEngine.Material
		File Offset 0x04C2B5B0
		Ram Offset 0x184c2c1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceMaterial
			Type: UnityEngine.Material
			Default Value: 
	Method: ReturnMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C2B610
		Ram Offset 0x184c2c210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: material
			Type: UnityEngine.Material
			Default Value: 
	Method: CopyNormalMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C2B480
		Ram Offset 0x184c2c080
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
		File Offset 0x04C2B350
		Ram Offset 0x184c2bf50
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
		File Offset 0x04C2B290
		Ram Offset 0x184c2be90
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C2B670
		Ram Offset 0x184c2c270
		Virtual Method Slot: 65535
