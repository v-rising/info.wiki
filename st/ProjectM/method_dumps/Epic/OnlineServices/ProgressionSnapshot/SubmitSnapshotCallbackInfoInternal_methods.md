Type: SubmitSnapshotCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfoInternal
	System.UInt32 get_SnapshotId()
		System.UInt32 m_SnapshotId = this.m_SnapshotId
		return m_SnapshotId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData


