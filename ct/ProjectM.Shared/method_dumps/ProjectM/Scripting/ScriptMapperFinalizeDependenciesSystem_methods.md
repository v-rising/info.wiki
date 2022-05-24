Type: ScriptMapperFinalizeDependenciesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperFinalizeDependenciesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper orCreateSystem = world.GetOrCreateSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperFinalizeDependenciesSystem
	System.Void OnUpdate()
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		_ScriptMapper.FinalizeDependencies()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperFinalizeDependenciesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptMapperFinalizeDependenciesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


