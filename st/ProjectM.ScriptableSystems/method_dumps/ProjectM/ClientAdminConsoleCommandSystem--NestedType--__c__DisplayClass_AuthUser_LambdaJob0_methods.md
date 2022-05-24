Type: <>c__DisplayClass_AuthUser_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user)

		[instruction error - managed method being called is null]

		if ( == 0)
		    Unity.Collections.FixedString64 characterName = user.CharacterName
		    System.String characterName2 = this.characterName
		      = user.
		    System.Byte byte0014 = user.CharacterName.bytes.offset0016.byte0014
		    System.Byte byte00142 = user.CharacterName.bytes.offset0032.byte0014

		    System.Boolean boolean = .Equals(characterName2) //(String other)

		    if (boolean != False)
		        this.userEntity = entity
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass11_0& displayClass)
		this.userEntity = constant1
		System.String characterName = displayClass.characterName
		this.characterName = characterName



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.userEntity = constant1
		System.String characterName = this.characterName
		displayClass.characterName = characterName



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0 <>c__DisplayClass_AuthUser_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0>(jobStructPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		if (<>c__DisplayClass_AuthUser_LambdaJob0 == 0)
		    System.String characterName = <>c__DisplayClass_AuthUser_LambdaJob0.characterName

		    System.Boolean boolean = .Equals(characterName) //(String other)

		    if (boolean != False)
		        <>c__DisplayClass_AuthUser_LambdaJob0.userEntity = runtimes
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_AuthUser_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientAdminConsoleCommandSystem componentSystem, ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass11_0& displayClass)
		this.userEntity = constant1
		System.String characterName = displayClass.characterName
		this.characterName = characterName


