Type: ReplaceAbilityOnSlotWhenMountedBuff_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared
	static System.Void ClearModifications(Unity.Entities.EntityManager entityManager, ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData& data, EntityCommandBufferSafe ecb)
		Unity.Entities.Entity targetEntity = data.TargetEntity
		ulong local4 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement> buffer = .GetBuffer<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>(targetEntity) //(Entity entity)
		    ulong local7 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement item = .Item

		        T item2 = .Item
		          = .

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupSlot>()

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> buffer2 = .GetBuffer<ProjectM.PrefabGUIDModificationBuffer>(local4) //(Entity entity)
		            ProjectM.ModificationId local15 = item.ModId

		            System.Boolean boolean3 = .RemoveModification(local15, local4) //(ModificationId id, DynamicBuffer`1 modifications)

		            .SetComponentData<ProjectM.AbilityGroupSlot>()

		            ecb.AddComponent<ProjectM.AbilityGroupSlot/DirtyTag>()
		        endif
                
		        local7 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    .Clear()
		endif
        
		return


