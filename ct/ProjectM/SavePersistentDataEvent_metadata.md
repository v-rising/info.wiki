Type: ProjectM.SavePersistentDataEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: Reason
		Type: ProjectM.SaveReason
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SaveName
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x4
		Has Default: False
