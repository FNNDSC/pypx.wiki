# ``px-find``

## Overview

## Help

## CLI use

## Python module syntax


px-find
===============

about px-find
-------------------
``px-find`` is a wrapper around dcmtk findscu_.

``px-find`` finds series on a PACS server given a vast array of parameters. See ``px-find --help`` for the full list. In stand-alone cases, ``px-find`` will often be used to Query and generate a console friendly formatted report.

::

    ``px-find`` sends query keys to an SCP and awaits responses.
    The application can be used to test SCPs of the Query/Retrieve 
    and Basic Worklist Management Service Classes.
    -- DCMTK, about findscu.

px-find script
-------------------

.. code-block:: bash

   # need some help?
   px-find --synopsis


   # find data in Orthanc PACS server
   # calling aet: CHIPS
   # called aet: ORTHANC
   # Orthanc PACS server IP: 127.0.0.1
   # Orthanc PACS server port: 4242
   # findscu executable: /usr/bin/findscu

    docker run                      \
        --rm -ti                    \
        fnndsc/pypx                 \
        --px-find                   \
        --aet CHIPS                 \
        --aec ORTHANC               \
        --serverIP  10.72.76.155    \
        --serverPort 4242           \
        --PatientID LILLA-9731      \
        --printReport rawText       \
        --colorize dark

will return




   # output
   #   {'status': 'success',
   #    'command': '/usr/local/bin/findscu -xi -S 
   #      -k InstanceNumber
   #      -k ModalitiesInStudy
   #      -k NumberOfSeriesRelatedInstances
   #      -k PatientBirthDate
   #      -k "PatientID=32124"
   #      -k PatientName
   #      -k PatientSex
   #      -k PerformedStationAETitle
   #      -k "QueryRetrieveLevel=SERIES"
   #      -k SeriesDate
   #      -k SeriesDescription
   #      -k SeriesInstanceUID
   #      -k StudyDate
   #      -k StudyDescription
   #      -k StudyInstanceUID 
   #      -aec ORTHANC -aet CHIPS 127.0.0.1 4242',
   #    'data': [lot of stuff if a match] # [] if no results
   #    }

px-find module
-------------------

.. code-block:: python

   # in yourscript.py
   import pypx

   pacs_settings = {
     'executable': '/usr/local/bin/findscu',
     'aec': 'ORTHANC',
     'aet': 'CHIPS',
     'server_ip': '127.0.0.1',
     'server_port': '4242',
   }

   # query parameters
   query_settings = {
       'PatientID': 32124,
    }

   # python 3.5 ** syntax
   output = pypx.find({**pacs_settings, **query_settings})
   print(output)

   # output
   #   {'status': 'success',
   #    'command': '/usr/local/bin/findscu -xi -S 
   #      -k InstanceNumber
   #      -k ModalitiesInStudy
   #      -k NumberOfSeriesRelatedInstances
   #      -k PatientBirthDate
   #      -k "PatientID=32124"
   #      -k PatientName
   #      -k PatientSex
   #      -k PerformedStationAETitle
   #      -k "QueryRetrieveLevel=SERIES"
   #      -k SeriesDate
   #      -k SeriesDescription
   #      -k SeriesInstanceUID
   #      -k StudyDate
   #      -k StudyDescription
   #      -k StudyInstanceUID 
   #      -aec ORTHANC -aet CHIPS 127.0.0.1 4242',
   #    'data': [lot of stuff if a match] # [] if no results
   #    }
