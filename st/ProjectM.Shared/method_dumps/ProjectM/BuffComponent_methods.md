Type: BuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.BuffType_Editor buffType = this.BuffType
		ulong local5 = 0
		ulong local6 = 0

		if (buffType != 0)

		    if (buffType != 0)

		        if (buffType != 0)

		            if (buffType == 1)
		            else
		                System.Boolean local8 = this.Merge_KeepOldest != local5
		                local8 += 1
		            else
		                System.Boolean local10 = this.Stack_KeepOldest != local5
		                local10 += 1
		                System.Byte stack_MaxPerTarget = this.Stack_MaxPerTarget
		            else
		            endif
                    
		        endif
                
		    endif
            

		    System.Boolean boolean = buffType.AddComponentData<ProjectM.Buff>()

		    System.Boolean boolean2 = buffType.AddComponentData<ProjectM.Attach>(entity, local6) //(Entity entity, T componentData)

		    if (this.Persists_Through_Death == local6)
                goto INSN_180FB6975
            endif

		    System.Boolean boolean3 = buffType.AddComponent<ProjectM.Buff_Persists_Through_Death>(entity) //(Entity entity)

		    INSN_180FB6975:

		    if (this.Destroy_On_Owner_Death == local6)
                goto INSN_180FB698E
            endif

		    System.Boolean boolean4 = buffType.AddComponent<ProjectM.Buff_Destroy_On_Owner_Death>(entity) //(Entity entity)

		    INSN_180FB698E:
		    return
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		ProjectM.EntityOwnerComponent component = base.GetComponent<ProjectM.EntityOwnerComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		    syncedCollection.Include<ProjectM.EntityCreator>(this) //(StunlockBehaviour componentSource)
		endif
        

		if (this.ForceSync == False)
            goto INSN_180FB6AD4
        endif

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		INSN_180FB6AD4:

		if (this.AllowTranslationSync != False)
            goto INSN_180FB6AF1
        endif

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		INSN_180FB6AF1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffComponent
	System.Void .ctor()
		this.Stack_MaxPerTarget = 257
		this.Merge_ResetAge = True

		base..ctor()
		return


