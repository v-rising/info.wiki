Type: ProjectM.DirectionalShieldFilterCheck:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: GetEntityOwner
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GetProjectile
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Projectile>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamChecker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.DirectionalShieldFilterCheck
		File Offset 0x049CF390
		Ram Offset 0x1849cff90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: cachedCheckedTeams
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: CheckFilter:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049CF1F0
		Ram Offset 0x1849cfdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filter
			Type: ProjectM.DirectionalShieldFilter
			Default Value: 
		Parameter 1:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: spellType
			Type: ProjectM.SpellFilterEnum
			Default Value: 