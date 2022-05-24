Type: ProjectM.ClanInviteRequest:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ClanEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ToUser
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FromUser
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x18
		Has Default: False
