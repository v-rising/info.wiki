Type: NetworkIdSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> GetNetworkIdMapAndComplete()

		this.Complete()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> GetNetworkIdMapAsync(Unity.Jobs.JobHandle& dependency)
		  = dependency.
		il2cppMethodInfo. = 
		  = dependency.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void ResetDependency()

		.Complete()
		ulong local2 = 0
		this._Dependency = local2
		this._Dependency = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void AddDependency(Unity.Jobs.JobHandle dependency)
		Unity.Jobs.JobHandle _Dependency = this._Dependency

		[instruction error - managed method being called is null]
		this._Dependency = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(0x40000, 4) //(Int32 capacity, Allocator allocator)
		ulong local3 = 0
		this._NetworkIdToEntityMap = local1

		base.Enabled = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkIdSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


