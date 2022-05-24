Type: AbilityGetters


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGetters
	static ProjectM.AbilityGetters Create(Unity.Entities.SystemBase systemBase, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked, ProjectM.GameplayConditionChecker conditionChecker)
		System.Int64 local3 = 0x8A8
		System.Int64 local4 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> local5 = .GetBufferFromEntity<ProjectM.AbilityStateBuffer>()
		System.Int64 local6 = 1
		  = local5.

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> local8 = .GetBufferFromEntity<ProjectM.AbilityGroupSlotBuffer>()
		System.Int64 local9 = 1
		  = local8.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityChargesState> local11 = .GetComponentDataFromEntity<ProjectM.AbilityChargesState>()
		ulong local12 = 0
		Unity.Entities.LookupCache local13 = local11.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState> local14 = .GetComponentDataFromEntity<ProjectM.AbilityCooldownState>()
		System.Int64 local15 = 1
		Unity.Entities.LookupCache local16 = local14.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState> local17 = .GetComponentDataFromEntity<ProjectM.AbilityGroupComboState>()
		ulong local18 = 0
		Unity.Entities.LookupCache local19 = local17.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupResetComboState> local20 = .GetComponentDataFromEntity<ProjectM.AbilityGroupResetComboState>()
		System.Int64 local21 = 1
		Unity.Entities.LookupCache local22 = local20.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityIgnoreSettings> local23 = .GetComponentDataFromEntity<ProjectM.AbilityIgnoreSettings>()
		System.Int64 local24 = 1
		Unity.Entities.LookupCache local25 = local23.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityPriority> local26 = .GetComponentDataFromEntity<ProjectM.AbilityPriority>()
		ulong local27 = 0
		Unity.Entities.LookupCache local28 = local26.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> local29 = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot>()
		ulong local30 = 0
		Unity.Entities.LookupCache local31 = local29.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> local32 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		System.Int64 local33 = 1
		Unity.Entities.LookupCache local34 = local32.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastTimeData> local35 = .GetComponentDataFromEntity<ProjectM.AbilityCastTimeData>()
		System.Int64 local36 = 1
		Unity.Entities.LookupCache local37 = local35.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityInterruptData> local38 = .GetComponentDataFromEntity<ProjectM.AbilityInterruptData>()
		System.Int64 local39 = 1
		Unity.Entities.LookupCache local40 = local38.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EnergyRequirement> local41 = .GetComponentDataFromEntity<ProjectM.EnergyRequirement>()
		ulong local42 = 0
		Unity.Entities.LookupCache local43 = local41.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Energy> local44 = .GetComponentDataFromEntity<ProjectM.Energy>()
		ulong local45 = 0
		Unity.Entities.LookupCache local46 = local44.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast> local47 = .GetBufferFromEntity<ProjectM.AbilitySpawnPrefabOnCast>()
		System.Int64 local48 = 1
		  = local47.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> local49 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		System.Int64 local50 = 1
		Unity.Entities.LookupCache local51 = local49.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local52 = .GetComponentDataFromEntity<ProjectM.Team>()
		System.Int64 local53 = 1
		Unity.Entities.LookupCache local54 = local52.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> local55 = .GetComponentDataFromEntity<ProjectM.Buff>()
		System.Int64 local56 = 1
		Unity.Entities.LookupCache local57 = local55.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buffable> local58 = .GetComponentDataFromEntity<ProjectM.Buffable>()
		ulong local59 = 0
		Unity.Entities.LookupCache local60 = local58.m_Cache

		ProjectM.TeamChecker local62 = ProjectM.TeamChecker.Create()
		System.Int64 local63 = 2
		System.Int32 local64 = local62._GetUnitTeam.m_TypeIndex


