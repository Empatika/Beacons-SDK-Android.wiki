         
         package com.empatika.beaconsdk.tracker.model;
         
         /**
          * Enum with beacons possible proximities.
          */
         public enum BeaconProximity {
             /**
              * Undetermined proximity, possible dead beacon
              */
             UNKNOWN,
             /**
              * Approximately less then 0.5m
              */
             IMMEDIATE,
             /**
              * Between 0.5m and 4m
              */
             NEAR,
             /**
              * Greater then 4m
              */
             FAR
         }