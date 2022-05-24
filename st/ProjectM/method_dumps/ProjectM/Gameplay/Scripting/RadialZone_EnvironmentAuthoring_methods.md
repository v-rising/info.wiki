Type: RadialZone_EnvironmentAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring
	System.Void OnDrawGizmosSelected()
		ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres = this.Spheres
		ulong local2 = 0

		System.Int32 count = spheres.Count

		if (local2 < count)

		    UnityEngine.Transform transform = base.transform
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres2 = this.Spheres

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item = spheres2.Item
		    System.Single single = item.Offset.z

		    [instruction error - managed method being called is null]
		      = single.

		    UnityEngine.Vector3 vector3 = spheres2.TransformPoint()
		    System.Single single2 = vector3.z

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Quaternion rotation = this.rotation

		    UnityEngine.Transform transform3 = base.transform

		    UnityEngine.Vector3 lossyScale = this.lossyScale
		    System.Single single3 = lossyScale.z

		    UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		    System.Single single4 = matrix4x4.m02

		    UnityEngine.Gizmos.set_matrix()

		    UnityEngine.Color color = UnityEngine.Gizmos.color
		    ulong local31 = 0

		    [instruction error - managed method being called is null]

		    UnityEngine.Gizmos.set_color()

		    [instruction error - managed method being called is null]
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres3 = this.Spheres
		      = local31.

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item2 = spheres3.Item

		    UnityEngine.Gizmos.DrawSphere()
		    ulong local39 = 0

		    [instruction error - managed method being called is null]

		    UnityEngine.Gizmos.set_color()

		    [instruction error - managed method being called is null]
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres4 = this.Spheres
		      = local39.

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item3 = spheres4.Item

		    UnityEngine.Gizmos.DrawWireSphere()

		    UnityEngine.Gizmos.set_color()
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres5 = this.Spheres
		    local2 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.RadialZone_Environment_HitSpheres> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.RadialZone_Environment_HitSpheres>(entity) //(Entity entity)
		ulong local5 = 0
		ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres = this.Spheres

		System.Int32 count = spheres.Count

		if (local5 < count)
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres2 = this.Spheres

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item = spheres2.Item
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres3 = this.Spheres

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item2 = spheres3.Item

		    System.Int32 int32 = spheres3.Add(local5) //(T elem)
		    ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres spheres4 = this.Spheres
		    local5 += 1
		endif
        
		ProjectM.WeakAssetReference`1<ProjectM.BuffComponent> debuff = this.Debuff

		ProjectM.PrefabGUID prefabGUID = debuff.GetPrefabGUID()
		System.Int32 local19 = prefabGUID.GuidHash

		System.Boolean boolean = debuff.AddComponentData<ProjectM.Gameplay.Scripting.RadialZone_Environment_Data>()

		if (this.EffectSequence == 0)
            goto INSN_184B01D3F
        endif
		System.Single additionalRadius = this.AdditionalRadius
		ulong local22 = 0

		[instruction error - managed method being called is null]

		if (local22 != 0)
            goto INSN_184B01CD3
        endif

		INSN_184B01CD3:
		ProjectM.Sequencer.SequenceField effectSequence = this.EffectSequence

		ProjectM.SequenceGUID sequenceGUID = effectSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean2 = effectSequence.AddComponentData<ProjectM.Gameplay.Scripting.RadialZone_Sequence>()

		INSN_184B01D3F:

		System.Boolean boolean3 = effectSequence.AddComponent<ProjectM.Scripting.ScriptSpawn>(entity) //(Entity entity)

		System.Boolean boolean4 = effectSequence.AddComponent<ProjectM.Scripting.ScriptUpdate>(entity) //(Entity entity)

		System.Boolean boolean5 = effectSequence.AddComponent<ProjectM.DisableWhenNoPlayersInRange>(entity) //(Entity entity)

		if (this.RemoveOnExit != False)
            goto INSN_184B01DB0
        endif

		System.Boolean boolean6 = effectSequence.AddComponent<ProjectM.Gameplay.Scripting.GarlicArea>(entity) //(Entity entity)
		return

		INSN_184B01DB0:

		System.Boolean boolean7 = effectSequence.AddComponent<ProjectM.Gameplay.Scripting.HolyArea>(entity) //(Entity entity)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring
	System.Void .ctor()
		ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres environmentSpheres = new ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres()

		environmentSpheres..ctor()
		this.Spheres = environmentSpheres
		this.AdditionalRadius = 1
		this.RemoveOnExit = True

		base..ctor()
		return


