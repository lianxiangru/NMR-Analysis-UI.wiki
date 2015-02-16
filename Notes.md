How to cx_freeze the program successfully
----
You need to copy the libifcoremd.dll and libmmd.dll from 'X:\Python34\Lib\site-packages\numpy\core' to your exe folder. This dependency lost could be found by using Dependency Walker.

You have to add this import to your setup.py explicitly: (according to 'http://stackoverflow.com/questions/20169728/exe-created-with-py2exe-doesnt-work-and-returns-logfile-with-errors' and 'http://stackoverflow.com/questions/16243141/cx-freeze-and-scipy-importerror-cannot-import-name-vode')

    buildOptions = dict(
        includes=[r'scipy.sparse.csgraph._validation', r'scipy.special._ufuncs_cxx', r'scipy.integrate.vode', r'scipy.integrate.lsoda'],
        packages=[]
    )

    executables = [Executable(script='MainWindow.py', base="Win32GUI",)] # base for not showing terminal

    setup(name= 'NmrAnalysis',
          version = '1.0',
          description = 'Analysis System by iceorange',
          options = dict(build_exe = buildOptions),
          executables = executables
          )



