Type: <>c__DisplayClass_GetAndConvertBlockersToWorldSpace


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem/ProjectM.Terrain.<>c__DisplayClass_GetAndConvertBlockersToWorldSpace
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		if (this.blockerCount > local1)
		    ulong local3 = 0

		    Unity.Mathematics.float3 local4 = this.Position
		    ulong local5 = 0
		    System.Single local6 = local4.z

		    Unity.Mathematics.quaternion local7 = this.Rotation
		    ulong local8 = 0
		    Unity.Collections.NativeArray`1<ProjectM.Terrain.SceneryObjectBlocker> local9 = this.blockers
		    local2 += 1
		    System.Int32 24 = 24
		    System.Int32 64 = 64
		    Unity.Collections.NativeArray`1<Unity.Physics.Aabb> local10 = this.blockerAabbs



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem/ProjectM.Terrain.<>c__DisplayClass_GetAndConvertBlockersToWorldSpace
	System.Void ReadFromDisplayClass(ProjectM.Terrain.HideScenerySystem/<>c__DisplayClass9_0& displayClass)
		System.Int32 blockerCount = displayClass.blockerCount
		this.blockerCount = blockerCount
		this.localToWorlds = constant1
		Unity.Collections.NativeArray`1<ProjectM.Terrain.SceneryObjectBlocker> blockers = displayClass.blockers
		this.blockers = blockers
		Unity.Collections.NativeArray`1<Unity.Physics.Aabb> blockerAabbs = displayClass.blockerAabbs
		this.blockerAabbs = blockerAabbs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem/ProjectM.Terrain.<>c__DisplayClass_GetAndConvertBlockersToWorldSpace
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem/ProjectM.Terrain.<>c__DisplayClass_GetAndConvertBlockersToWorldSpace
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.HideScenerySystem componentSystem, ProjectM.Terrain.HideScenerySystem/<>c__DisplayClass9_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return


