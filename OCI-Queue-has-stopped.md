When the OCI queue hangs there is often one job that stops the execution and it does not get removed, so it will be on top of the queue and always run as the first job. 

To see the job you can access: 

`https://download.kortforsyningen.dk/admin/reports/kms-oci-queue`

The job at the top will probably we the one who makes all the evilness and breaks. 

* Log on to the server `shh kfadm@live.gst.adapt.dk`
* Check that the job actually exists in the jobs folder `/home/drupal/kms.live/site/htdocs/sites/default/files/kms_oci_queue/jobs`
* If the job is present you can delete it with `drush eval 'kms_test_delete_job(JOB_NUMBER)'`

Eg. `drush eval 'kms_test_delete_job(329009000)'`