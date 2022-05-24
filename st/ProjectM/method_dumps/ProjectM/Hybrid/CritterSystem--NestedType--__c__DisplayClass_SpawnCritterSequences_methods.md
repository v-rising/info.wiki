Type: <>c__DisplayClass_SpawnCritterSequences


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	System.Void OriginalLambdaBody(Unity.Entities.Entity& entity, ProjectM.CritterData& critter)
		ProjectM.CritterState state = critter.State
		ulong local4 = 0

		if (local4 <= 1)
		    ulong local5 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local4 == 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		    else
		    else

		        if (state == 11)
		            ProjectM.SequenceGUID steppedOnSequenceGuid = critter.SteppedOnSequenceGuid
		            ulong local8 = 0

		            [instruction error - managed method being called is null]
		            System.Int32 local10 = steppedOnSequenceGuid.GuidHash

		            [instruction error - managed method being called is null]

		            if (local4 == 0)
		                //UNKNOWN CLASS OFFSET READ HERE
		                  = local4.
		            endif
                    

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity item = .Item

		            Unity.Entities.EntityManager entityManager = .EntityManager
		              = .
		            ulong local15 = 0
		            Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        else
		        endif
                

		        UnityEngine.Debug.LogError("Failed playing stepped on sequence for critter as sequence GUID was empty.") //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	System.Void WriteToDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 88 = 88
		System.Int32 88 = 88

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences <>c__DisplayClass_SpawnCritterSequences = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_SpawnCritterSequences.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_SpawnCritterSequences
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.CritterSystem componentSystem, ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		this.<>4__this = constant1


