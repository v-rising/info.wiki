Type: ProjectM.PrefabGUID:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.PrefabGUID>

	Field: GuidHash
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D2CDF0
		Ram Offset 0x180d2dff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidHash
			Type: System.Int32
			Default Value: 
	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0139A1D0
		Ram Offset 0x18139b3d0
		Virtual Method Slot: 65535

	Method: HasValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E866E0
		Ram Offset 0x185e878e0
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

	Method: FromGuidString:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x05E866A0
		Ram Offset 0x185e878a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assetGuid
			Type: System.String
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EDF550
		Ram Offset 0x182ee0750
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EDF5F0
		Ram Offset 0x182ee07f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EDF5E0
		Ram Offset 0x182ee07e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E86620
		Ram Offset 0x185e87820
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01072F40
		Ram Offset 0x181074140
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E866F0
		Ram Offset 0x185e878f0
		Virtual Method Slot: 3
