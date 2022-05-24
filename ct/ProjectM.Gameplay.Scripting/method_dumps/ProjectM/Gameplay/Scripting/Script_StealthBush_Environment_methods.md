Type: Script_StealthBush_Environment


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment
	System.Void OnDrawGizmosSelected()
		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres = this.Spheres
		ulong local2 = 0

		System.Int32 count = spheres.Count

		if (local2 < count)

		    UnityEngine.Transform transform = base.transform
		    ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres2 = this.Spheres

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

		    [instruction error - managed method being called is null]

		    UnityEngine.Gizmos.set_color()
		    ulong local33 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres3 = this.Spheres
		      = local33.

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item2 = spheres3.Item

		    UnityEngine.Gizmos.DrawSphere()

		    UnityEngine.Gizmos.set_color()
		    ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres4 = this.Spheres
		    local2 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres = this.Spheres

		System.Int32 count = spheres.Count

		if (local6 < count)
		    ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres2 = this.Spheres

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item = spheres2.Item
		    ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres3 = this.Spheres
		    System.Single single = item.Offset.z

		    ProjectM.Gameplay.Scripting.Environment_HitSphere item2 = spheres3.Item
		    single = local15

		    System.Int32 int32 = .Add()
		    ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres spheres4 = this.Spheres
		    local5 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths> dynamicBuffer2 = .AddBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths>()
		ulong local19 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data>(entity, local19) //(Entity entity, T componentData)
		ulong local21 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Scripting.ScriptSpawn>(entity, local21) //(Entity entity, T componentData)
		ulong local23 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.Scripting.ScriptUpdate>(entity, local23) //(Entity entity, T componentData)

		System.Boolean boolean4 = .AddComponent<ProjectM.DisableWhenNoPlayersInRange>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment
	System.Void .ctor()
		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres environmentSpheres = new ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres()

		environmentSpheres..ctor()
		this.Spheres = environmentSpheres

		base..ctor()
		return


