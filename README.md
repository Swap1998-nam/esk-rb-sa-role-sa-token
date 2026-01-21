# esk-rb-sa-role-sa-token
8  kubectl get pods
    9  cd .kube/
   10  ls
   11  rm config 
   12  ls
   13  aws eks update-kubeconfig --region ap-south-1 --name itkannadigaru-cluster
   14  ls
   15  cd ..
   16  kubectl get pods
   17  aws configure
   18  kubectl get pods
   19  kubectl get nodes
   20  kubectl create ns itkannadigaru
   21  kubectl get ns
   22  vim sa.yml
   23  kubectl apply -f sa.yml -n itkannadigaru
   24  kubectl create ns microdegree
   25  kubectl apply -f sa.yml -n itkannadigaru
   26  kubectl apply -f sa.yml -n microdegree
   27  kubectl get sa -n microdegree
   28  vi role.yml
   29  kubectl apply -f role.yml -n microdegree
   30  vim rb.yml
   31  kubectl apply -f rb.yml 
   32  vi sa-token.yml
   33  kubectl apply -f sa-token.yml -n microdegree
   34  kubectl get secret -n microdegree
   35  kubectl describe secret -n microdegree
   
