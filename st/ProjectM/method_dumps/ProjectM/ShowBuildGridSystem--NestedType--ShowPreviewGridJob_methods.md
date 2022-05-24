Type: ShowPreviewGridJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ShowPreviewGridJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 local3 = .GetTotalTiles()

		Unity.Entities.DynamicBuffer`1<T> local4 = .Item

		Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> local6 = .Reinterpret<UnityEngine.Color32>()

		.ResizeUninitialized(local3) //(Int32 length)

		Unity.Collections.NativeArray`1<T> local8 = .AsNativeArray()

		if (local3 > 0)
		    ulong local10 = 0
		    Unity.Collections.NativeArray`1<ProjectM.PlacementData> local11 = this.GridPlacementArray
		    local11 += local10
		    ulong local12 = 0


