Type: CollisionDetection


	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	System.Void .ctor(Unity.Collections.NativeMultiHashMap`2<Unity.Mathematics.int2,ProjectM.DetectedEntity> entityMap)
		this.EntityMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	static Unity.Mathematics.int2 ToCell(Unity.Mathematics.float3 position)
		System.Single local1 =  * 0.0625
		System.Single single = position.z
		System.Single local3 = single * 0.0625
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	Unity.Collections.NativeList`1<ProjectM.CastResult> OverlappingCircle(Unity.Mathematics.float3 position, System.Single radius, System.Boolean includeDead, System.Boolean ignoreOtherRadius)
		ulong local5 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		System.Boolean boolean = position.OverlappingCircle()
		this.EntityMap = local5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	System.Boolean OverlappingCircle(Unity.Mathematics.float3 position, System.Single radius, Unity.Collections.NativeList`1<ProjectM.CastResult> results, System.Boolean includeDead, System.Boolean ignoreOtherRadius)
		ulong local6 = 0

		results.Clear()
		System.Single single = position.z
		System.Single single2 = position.z

		Unity.Mathematics.int2 int2 = ProjectM.CollisionDetection.ToCell()
		ulong local11 = 0

		Unity.Mathematics.int2 int22 = ProjectM.CollisionDetection.ToCell()
		int22 += 1

		if (int2 < int22)
		    System.Int32 local13 = int2.x

		    if (int2 < int22)

		        System.Boolean boolean = this.TryGetFirstValue()

		        if (boolean != False)

		            while ( != 0)

		                if ( != 0)

		                    results.Add(local11) //(T& value)
		                endif
                        

		                System.Boolean boolean2 = this.TryGetNextValue(local6, local6) //(TValue& item, NativeMultiHashMapIterator`1& it)

		                if (boolean2 == False)
		                endwhile
                        
		                goto INSN_1813C54CF
                        
		                local13 += 1
		            endif
                    
		            int2 += 1
		        endif
                

		        System.Int32 length = results.Length
		        System.Boolean local18 = length > 0
		        return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	Unity.Collections.NativeList`1<ProjectM.CastResult> OverlappingCircleSortedClosestFirst(Unity.Mathematics.float3 position, System.Single radius, System.Boolean includeDead)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		System.Boolean boolean = position.OverlappingCircle()
		ulong local9 = 0
		this.EntityMap = local4

		Unity.Collections.NativeSortExtension.Sort<ProjectM.CastResult, ProjectM.CollisionDetection/SortResultByDistance>(local4, local9) //(NativeList`1 list, U comp)
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	System.Boolean OverlappingCircleSortedClosestFirst(Unity.Mathematics.float3 position, System.Single radius, Unity.Collections.NativeList`1<ProjectM.CastResult> results, System.Boolean includeDead)
		System.Single single = position.z

		System.Boolean boolean = this.OverlappingCircle()

		Unity.Collections.NativeSortExtension.Sort<ProjectM.CastResult, ProjectM.CollisionDetection/SortResultByDistance>()

		System.Int32 length = results.Length
		System.Boolean local14 = length > 0
		return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection
	static System.Boolean IsColliding(Unity.Mathematics.float2 position, System.Single radius, ProjectM.DetectedEntity& detectedEntity, System.Single& distanceSqr)
		System.Single single = detectedEntity.Position.z
		System.Single radius = detectedEntity.Radius
		distanceSqr.m_value = 
		return single


