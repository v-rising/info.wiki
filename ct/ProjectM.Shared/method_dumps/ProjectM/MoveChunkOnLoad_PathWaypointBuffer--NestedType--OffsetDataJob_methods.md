Type: OffsetDataJob


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveChunkOnLoad_PathWaypointBuffer/OffsetDataJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Collections.NativeArray`1<ProjectM.PathWaypointNode> nativeArray = .GetNativeArray<ProjectM.PathWaypointNode>()

		..ctor()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.PathWaypointNodeWait> waitComponentType = this.WaitComponentType

		System.Boolean boolean = chunk.Has<ProjectM.PathWaypointNodeWait>(waitComponentType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		if (boolean != False)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.PathWaypointNodeWait> waitComponentType2 = this.WaitComponentType

		    Unity.Collections.NativeArray`1<ProjectM.PathWaypointNodeWait> nativeArray2 = chunk.GetNativeArray<ProjectM.PathWaypointNodeWait>()
		endif
        
		ulong local15 = 0

		System.Int32 count = chunk.Count

		if (count <= 0)
            goto INSN_181CE9555
        endif

		System.Boolean boolean2 = .Has<ProjectM.PathWaypointNodeWait>()
		  = boolean2.
		  = boolean2.
		  = boolean2.

		Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		System.Single single = position.z

		if (local15 >= )
            goto INSN_181CE94EA
        endif

		if (local4 == 0)
            goto INSN_181CE94EA
        endif

		T value = single.Value

		Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.mul()
		ulong local37 = 0

		single..ctor()
		local15.m_value = local27

		INSN_181CE94EA:
		local15 += 1
		 += 12
		local15 += 24

		System.Int32 count2 = chunk.Count

		INSN_181CE9555:
		return


