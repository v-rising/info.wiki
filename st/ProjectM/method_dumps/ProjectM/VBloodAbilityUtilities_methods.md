Type: VBloodAbilityUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityUtilities
	static ProjectM.ApplyVBloodAbilityResult TryApplyVBloodAbility(Unity.Entities.SystemBase systemBase, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Entities.Entity character, ProjectM.UnlockedAbilityElement ability, ProjectM.VBloodAbilityApplyType applyType, System.Boolean primarySlot)

		ProjectM.ApplyVBloodAbilityResult applyVBloodAbilityResult = ProjectM.VBloodAbilityUtilities.TryApplyVBloodAbility()
		return applyVBloodAbilityResult



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityUtilities
	static ProjectM.ApplyVBloodAbilityResult TryApplyVBloodAbility(Unity.Entities.SystemBase systemBase, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, Unity.Entities.Entity character, ProjectM.PrefabGUID abilityGuid, ProjectM.VBloodAbilityApplyType applyType, System.Boolean primarySlot)
		System.Int32 local6 = abilityGuid.GuidHash
		ulong local7 = 0

		Unity.Entities.EntityManager entityManager = systemBase.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodAbilityOwnerData>()

		if (boolean != False)

		    System.Boolean boolean2 = prefabMap.TryGetValue()

		    if (boolean2 != False)

		        System.Boolean boolean3 = prefabMap.TryGetValue()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager2 = systemBase.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodAbilityData>()

		            if (boolean4 != False)

		                if ( != 5)

		                    if ( == 6)
		                    endif
                            
		                     += 6
		                endif
                        
		                ulong local17 = 0

		                Unity.Entities.EntityManager entityManager3 = systemBase.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.VBloodAbilityBuffEntry> buffer = systemBase.GetBuffer<ProjectM.VBloodAbilityBuffEntry>(local17) //(Entity entity)

		                System.Int32 length = systemBase.Length

		                T item = systemBase.Item

		                [instruction error - managed method being called is null]

		                if (item == 0)
                            goto INSN_184A8BA51
                        endif
		                local6 = length

		                systemBase.RemoveAtSwapBack(local6) //(Int32 index)
		                ulong local23 = 0

		                Unity.Entities.EntityManager entityManager4 = systemBase.EntityManager
		                ulong local26 = 0

		                ProjectM.Shared.DestroyUtility.Destroy(entityManager4, local23, local26) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                INSN_184A8BA51:
		                ulong local27 = 0

		                Unity.Entities.EntityManager entityManager5 = systemBase.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.VBloodAbilityBuffEntry> buffer2 = systemBase.GetBuffer<ProjectM.VBloodAbilityBuffEntry>(local27) //(Entity entity)

		                System.Int32 length2 = systemBase.Length
		                length = length2

		                T item2 = systemBase.Item

		                if ( != null)
                            goto INSN_184A8BB5C
                        endif

		                [instruction error - managed method being called is null]

		                if (item2 != 0)
                            goto INSN_184A8BC48
                        endif

		                if ( == 0)
                            goto INSN_184A8BB2E
                        endif

		                if ( != 1)
                            goto INSN_184A8BB5C
                        endif
		                return item2

		                INSN_184A8BB2E:
		                local6 = length

		                systemBase.RemoveAtSwapBack(local6) //(Int32 index)
		                ulong local33 = 0

		                Unity.Entities.EntityManager entityManager6 = systemBase.EntityManager
		                ulong local36 = 0

		                ProjectM.Shared.DestroyUtility.Destroy(entityManager6, local33, local36) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                INSN_184A8BB5C:
		                ulong local37 = 0

		                Unity.Entities.EntityManager entityManager7 = systemBase.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.VBloodAbilityBuffEntry> buffer3 = systemBase.GetBuffer<ProjectM.VBloodAbilityBuffEntry>(local37) //(Entity entity)

		                Unity.Entities.EntityManager entityManager8 = systemBase.EntityManager

		                System.Boolean boolean5 = systemBase.HasComponent<ProjectM.VBloodAbilityBuffEntry>()

		                if (boolean5 == False)
                            goto INSN_184A8BC41
                        endif
		                System.Int32 2 = 2

		                systemBase..ctor(2) //(Allocator label)

		                ProjectM.VBloodAbilityUtilities.InstantiateBuff()

		                Unity.Entities.EntityManager entityManager9 = systemBase.EntityManager

		                [instruction error - managed method being called is null]

		                systemBase.Dispose()

		                INSN_184A8BC41:

		                INSN_184A8BC48:
		            endif
                    
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityUtilities
	static System.Void InstantiateBuff(Unity.Entities.SystemBase systemBase, Unity.Entities.Entity character, Unity.Entities.Entity buffPrefab, ProjectM.PrefabGUID abilityGuid, System.Int32 slotId)
		System.Int32 local5 = abilityGuid.GuidHash
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = systemBase.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.VBloodAbilityBuffEntry>(character) //(Entity entity)

		if (boolean != False)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator label)

		    ProjectM.VBloodAbilityUtilities.InstantiateBuff()

		    Unity.Entities.EntityManager entityManager2 = systemBase.EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityUtilities
	static System.Void InstantiateBuff(Unity.Entities.SystemBase systemBase, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity character, Unity.Entities.Entity buffPrefab, ProjectM.PrefabGUID abilityGuid, System.Int32 slotId)
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 376
		ulong local9 = 0
		ulong local10 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local13 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int32 2 = 2


