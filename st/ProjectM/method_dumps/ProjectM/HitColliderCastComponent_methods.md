Type: HitColliderCastComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HitColliderCastComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.AoEFilterSettingsAsset prioritySettings = this.PrioritySettings
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(prioritySettings, local7) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = prioritySettings.HasComponent<ProjectM.HitColliderCast>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> dynamicBuffer = prioritySettings.AddBuffer<ProjectM.HitColliderCast>(entity) //(Entity entity)
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = prioritySettings.GetBuffer<ProjectM.HitColliderCast>(entity) //(Entity entity)
		    endif
            
		    ProjectM.CollisionShape shape = this.Shape
		    System.Boolean multiTargets = this.MultiTargets
		    ProjectM.Physics.CollisionFilterFlags primaryFilterFlags = this.PrimaryFilterFlags

		    if (multiTargets == False)
                goto INSN_184878C2B
            endif

		    INSN_184878C2B:
		    System.Int64 local16 = 1

		    if (multiTargets == False)
                goto INSN_184878C3D
            endif

		    INSN_184878C3D:
		    ulong local18 = 0
		    ProjectM.AoEFilterSettingsAsset prioritySettings2 = this.PrioritySettings

		    ProjectM.AoEFilterSettings aoEFilterSettings = multiTargets.ToFilterSettings()
		    System.Single melee_Cone_Angle = aoEFilterSettings.Melee_Cone_Angle
		    System.Single single = this.ShapeOffset.z

		    [instruction error - managed method being called is null]
		    System.Single cone_Angle = this.Cone_Angle
		    System.Single box_Width = this.Box_Width
		      = single.
		    System.Single cone_Radius = this.Cone_Radius
		    System.Single box_Height = this.Box_Height
		    System.Single box_Length = this.Box_Length

		    if (this.Shape != 3)
                goto INSN_184878CE0
            endif

		    INSN_184878CE0:
		    ProjectM.CollisionTrigger collisionTrigger = this.CollisionTrigger
		    System.Boolean continiousCollisionCheck = this.ContiniousCollisionCheck
		    System.Boolean local37 = this.IgnoreDirectionalShield == False
		    System.Boolean includeTerrain = this.IncludeTerrain
		    System.Boolean canHitThroughBlockSpellCollision = this.CanHitThroughBlockSpellCollision
		    box_Length = local32
		    System.Boolean ignoreImmaterial = this.IgnoreImmaterial
		    box_Length = local35

		    System.Int32 int32 = collisionTrigger.Add(prioritySettings2) //(T elem)
		    ProjectM.CollisionTrigger collisionTrigger2 = this.CollisionTrigger

		    if (collisionTrigger2 == 0)
                goto INSN_184878DA9
            endif

		    if (collisionTrigger2 == 0)
                goto INSN_184878E07
            endif

		    if (collisionTrigger2 == 0)
                goto INSN_184878DEF
            endif

		    if (collisionTrigger2 != 1)
                goto INSN_184878DBF
            endif

		    INSN_184878DA9:
		    ulong local45 = 0

		    System.Boolean boolean3 = collisionTrigger2.AddComponentData<ProjectM.HitColliderCast/CollisionCastOnUpdate>(entity, local45) //(Entity entity, T componentData)

		    INSN_184878DBF:

		    Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger> dynamicBuffer2 = collisionTrigger2.AddBuffer<ProjectM.HitTrigger>(entity) //(Entity entity)
		endif
        
		return

		INSN_184878DEF:
		ulong local48 = 0

		System.Boolean boolean4 = prioritySettings.AddComponentData<ProjectM.HitColliderCast/CollisionCastOnDestroy>(entity, local48) //(Entity entity, T componentData)

		INSN_184878E07:
		ulong local50 = 0

		System.Boolean boolean5 = prioritySettings.AddComponentData<ProjectM.HitColliderCast/CollisionCastOnSpawn>(entity, local50) //(Entity entity, T componentData)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HitColliderCastComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)



	Generated Pseudocode:

	Declaring Type: ProjectM.HitColliderCastComponent
	System.Void OnDrawGizmosSelected()
		ProjectM.CollisionShape shape = this.Shape

		if (shape != 0)

		    if (shape != 1)

		        if (shape != 2)

		            if (shape == 3)

		                UnityEngine.Transform transform = base.transform

		                UnityEngine.Vector3 position = this.position

		                UnityEngine.Gizmos.DrawSphere()

		                UnityEngine.Transform transform2 = base.transform

		                UnityEngine.Vector3 position2 = this.position

		                UnityEngine.Gizmos.DrawWireSphere()
		            endif
                    
		            return
		        endif
                

		        UnityEngine.Transform transform3 = base.transform

		        UnityEngine.Vector3 position3 = this.position
		    endif
            

		    UnityEngine.Transform transform4 = base.transform

		    UnityEngine.Vector3 position4 = this.position
		    System.Single box_Length = this.Box_Length
		    System.Single single = position4.z
		    System.Single local30 = box_Length * 0.5

		    UnityEngine.Gizmos.DrawWireCube()
		    return
		endif
        

		UnityEngine.Transform transform5 = base.transform

		UnityEngine.Vector3 position5 = this.position
		System.Single single2 = position5.z

		UnityEngine.Gizmos.DrawWireSphere()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HitColliderCastComponent
	System.Void .ctor()
		this.PrimaryTargets_Count = 1
		this.SecondaryTargets_Count = 10
		this.PrimaryFilterFlags = 8
		this.Cone_Radius = 2
		this.Cone_Angle = 90
		this.Box_Width = 1
		this.Box_Length = 2
		this.Box_Height = 1
		this.Circle_Radius = 2
		this.OuterCircle_Radius = 2
		this.InnerCircle_Radius = 1
		this.TerrainColliderModifier = 0.75

		base..ctor()
		return


