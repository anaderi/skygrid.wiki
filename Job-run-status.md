    {
        "job_name": "job_title", // taken from job_descriptor
        "environments": ["anaderi/ocean"],
        "owner": "anaderi",
        "app": "my_app_container",
        "workdir": "/opt/ship/build",
        "cmd": "/opt/ship/python/muonShieldOptimization/g4ex.py",
        "args": ["--runNumber=1", "--nEvents=123", "--ecut=1"], // actual arguments
        "exec_status_code": 0, // app exec return code
        "exec_message": "", // status message from job_runner
        "cmd_stdout": "", //
        "cmd_stderr": "", //
        "hw_config": {
            "IP": "192.168.1.1",
            "cpus": 1,
            "RAM": 512000,
            // ...
        },
        "progress": 50, // percent of completion
        "output_folder": "/" // where ouput of job is stored
    }