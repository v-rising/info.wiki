Type: FluffHeightPickingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem/FluffHeightPickingJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffConversionInstance> local2 = this.SurfaceFluffs
		System.Int64 local3 = index * 44

		System.Single local6 = ProjectM.Physics.Raycasting.GetHeight()
		ulong local7 = 0
		Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffConversionInstance> local8 = this.SurfaceFluffs
		local8.m_Buffer = 0


