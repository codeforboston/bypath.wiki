# 311 Complaint Object

Note that `case_title` and `type` will almost always be the same coming from 311. I suggest using both because it could give the *Public Advisory* model an option to use the fields more effectively. 
```json
- key: { (-KYEOAL912380KL-J) // <-- Firebase auto-generated via .$add({foo:bar}) or .push({foo:bar})
  case_id: 123352355245, // <case_enquiry_id>
  type: 'Sidewalk Repair (Make Safe)', // <type>
  case_title: 'Sidewalk Repair (Make Safe)', // <case_title>
  status: 'Open', // <CASE_STATUS>
  ontime_status: 'Overdue', // <OnTime_Status>
  open_dt: '2123lT1239a099:99', // <open_dt>
  closed_dt: '12123923842302', // <closed_dt>
  location: { // parsed and objectified from <LATITUDE> and <LONGITUDE>
    coords: {
      latitude: 42.342345234,
      longitude: 72.123123123,
    }
    address: '1 Main Street, Cambridge MA 02123', // <LOCATION>
    short_address: '1 Main Street', // <LOCATION_STREET_ADDRESS>
    neighborhood: 'asdfas', // <NEIGHBORHOOD>
  },
  image: 'xasdiafalskdjf;alksjf;alksjdf;as' // base 64 img data; will be blank for 311, useful for PA's
}
```

# Firebase schema

```json
master311: {
  $masterKey: { // ie. -KFW9123401LK-WF 
    <311 object as above>...
  }
}
geo: {
  $key: {  // ie. -KFW9123401LK-WF; $masterKey, $advisoryKey (... or even $commentKey)
    g: 'asdf980234',
    l: {
      0: 42.3421,
      1: 73.2342
    }
  }
}
cases_open: {
  $masterKey: true  // ie -KFW9123401LK-WF
}
cases_closed: {
  $masterKey: true
}
cases_by_type: {
  Sidewalk Repair (Make Safe): {
    $masterKey: true
  },
  Request for Snow Plowing: {},
  Graffiti: {},
  /// ...
}
cases_by_neighborhood: {
  Roxbury: {
    $masterKey: true
  },
  Dorchester: {},
  // ...
},

// maybe? so users could upload images referencing existing 311 complaints or PA's? 
case_images: {
  $masterOrAdvisoryKey: {
    $imageKey: {
      data: 'base 64 img data',
      time: 1231241234124,
  }
}

advisories: {
  $advisoryKey: {
    <same as 311 object schema, but not 311. open-source complaining>
  }
}
comments: {
  $masterOrAdvisorykey: {
    $commentKey: {
      message: 'Yea it really stinks over here!',
      location: {
        coords: {
          latitude: 71.2312,
          longitude: 41.1223
        }
        address: '1 Main St, Cambridge, MA 02144'
      },
      time: 1234101243132
    }
  }
}
upvotes: {
  $key: 12,
  $key: 43
}
downvotes: {
  $key: 81
}
```