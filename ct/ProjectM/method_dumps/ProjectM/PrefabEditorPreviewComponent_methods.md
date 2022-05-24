Type: PrefabEditorPreviewComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabEditorPreviewComponent
	System.Void OnEnable()
		ProjectM.PrefabGizmoDrawer prefabGizmoDrawer = new ProjectM.PrefabGizmoDrawer()

		prefabGizmoDrawer..ctor()
		this._Drawer = prefabGizmoDrawer
		ProjectM.PrefabGizmoDrawer _Drawer = this._Drawer
		ProjectM.PrefabGuidComponent prefab = this.Prefab

		_Drawer.Prefab = prefab
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabEditorPreviewComponent
	System.Void OnDisable()
		ProjectM.PrefabGizmoDrawer _Drawer = this._Drawer

		if (_Drawer != 0)

		    _Drawer.OnDisable()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabEditorPreviewComponent
	System.Void Update()
		ProjectM.PrefabGizmoDrawer _Drawer = this._Drawer

		if (_Drawer != 0)
		    ProjectM.PrefabGuidComponent prefab = this.Prefab

		    _Drawer.Prefab = prefab
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabEditorPreviewComponent
	System.Void OnDrawGizmos()
		ProjectM.PrefabGizmoDrawer _Drawer = this._Drawer

		if (_Drawer != 0)

		    UnityEngine.Transform transform = base.transform

		    _Drawer.Update_Step1_StageState(transform) //(Transform transform)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabEditorPreviewComponent
	System.Void OnDrawGizmosSelected()
		ProjectM.PrefabGizmoDrawer _Drawer = this._Drawer

		if (_Drawer != 0)

		    UnityEngine.Transform transform = base.transform

		    _Drawer.Update_Step1_StageState(transform) //(Transform transform)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabEditorPreviewComponent
	System.Void .ctor()

		base..ctor()
		return


