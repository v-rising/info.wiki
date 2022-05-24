Type: NetherSpawnPositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent netherSpawnCoffinPrefab = this.NetherSpawnCoffinPrefab

		System.Int32 guidHash = netherSpawnCoffinPrefab.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.NetherSpawnPosition>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionAuthoring
	System.Void OnDrawGizmos()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Color cyan = UnityEngine.Color.cyan

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Matrix4x4 localToWorldMatrix = this.localToWorldMatrix

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 one = UnityEngine.Vector3.one

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single = zero2.z

		UnityEngine.Gizmos.DrawSphere()

		UnityEngine.Gizmos.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionAuthoring
	System.Void OnDrawGizmosSelected()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Color cyan = UnityEngine.Color.cyan

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Matrix4x4 localToWorldMatrix = this.localToWorldMatrix

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		local13 = local12

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Color white = UnityEngine.Color.white

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		UnityEngine.Vector3 one2 = UnityEngine.Vector3.one

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		System.Single single = zero3.z

		UnityEngine.Gizmos.DrawSphere()

		UnityEngine.Gizmos.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetherSpawnPositionAuthoring
	System.Void .ctor()

		base..ctor()
		return


