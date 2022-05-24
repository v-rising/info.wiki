Type: ProjectM.Roofs.RoofInstanceTypeId:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.Roofs.RoofInstanceTypeId>

	Field: BlobType
		Type: ProjectM.Roofs.TileBlobRootType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BlobTypeRotation
		Type: ProjectM.Terrain.OrthogonalRotation
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RoofCategoryType
		Type: ProjectM.Roofs.RoofCategoryType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NorthOrnament
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SouthOrnament
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EastOrnament
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: WestOrnament
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BE40E0
		Ram Offset 0x184be4ce0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Roofs.RoofInstanceTypeId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04BE41C0
		Ram Offset 0x184be4dc0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BE4080
		Ram Offset 0x184be4c80
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 