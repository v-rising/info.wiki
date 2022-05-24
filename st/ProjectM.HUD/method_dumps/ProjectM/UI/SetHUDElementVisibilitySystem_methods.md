Type: SetHUDElementVisibilitySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetHUDElementVisibilitySystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetHUDElementVisibilitySystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		      = uIComponents2.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		        ulong local15 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(local2, local15) //(Object x, Object y)

		        if (boolean3 == False)

		            local2.UpdateVisibility()
		        endif
                
		        ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		        ProjectM.UI.UIDataSystem/UIComponents uIComponents3 = _UIDataSystem3.UI

		        System.String string = System.String.Format("Missing item in HUDElementComponents list on {0}", uIComponents3) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            

		    .Dispose()

		    if (local24 != 0)
                goto INSN_180C401C6
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180C401C6:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetHUDElementVisibilitySystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetHUDElementVisibilitySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


